# Build, Shape, and Extend an OpenClaw Agent with Foundry Local

A hands-on workshop: run an LLM **locally** with [Foundry Local](https://learn.microsoft.com/azure/foundry-local/) and drive it with an [OpenClaw](https://docs.openclaw.ai) agent on Windows. It is adapted from the AMD / Microsoft Ignite 2026 "OpenClaw on AMD" workshop, but the model runs on your own machine instead of a hosted API.

| # | Section | What you do |
|---|---------|-------------|
| 0 | Setup | Install Node.js, Foundry Local, OpenClaw; start a local model |
| 1 | Meet your agent | Onboard OpenClaw against Foundry Local, start the gateway, chat |
| 2 | Give it a task | The agent clones and sets up a Python project |
| 3 | Fix a bug | The agent finds, fixes and verifies a bug |
| 4 | Review panel | Coordinator + two specialist reviewers running in parallel |
| 5 | The challenge | Add a Fixer agent that applies the findings until tests pass |

> **Does OpenClaw install Foundry Local for you?** No. OpenClaw only ships a *Microsoft Foundry* (cloud, Azure CLI based) plugin. Foundry Local is installed separately, and OpenClaw talks to it as a generic **OpenAI-compatible custom provider**.

The companion notebook is [`OpenClaw.ipynb`](OpenClaw.ipynb) (same steps, runnable cell by cell with a Jupyter kernel).

---

## Hardware reality check (read this first)

OpenClaw sends a **large system prompt** (about 20k tokens with tool definitions) on every turn. Two limits decide whether a local setup is usable:

1. **Practical context limit of the model in Foundry Local.** The models declare a 32k context in `genai_config.json`, but on the tested build (Foundry Local 0.8.119) every CUDA model that loads accepted ~6k tokens and returned **HTTP 500 at ~10k tokens** (`qwen2.5-1.5b`, `qwen2.5-coder-7b`, `smollm3-3b`; `Phi-4-mini` already failed at ~6k). The log shows the cause is GPU memory: `BFCArena::AllocateRawInternal Failed to allocate memory for requested buffer of size 6097495552` (about 6 GB, equal to the card's VRAM). So this is a hardware limit; a GPU with more VRAM may get further (not verified). The CPU variant (`qwen2.5-1.5b-instruct-generic-cpu`) handled ~10k tokens in 143 s but failed at ~20k with a `GroupQueryAttention` error, so it is also just below OpenClaw's ~20k-token prompt. The newer catalog models (`qwen3.5-*`, `ministral-3-3b`) fail to load on this runtime (`genai_config.json ... Unknown value`), so they could not be checked.
2. **Prefill speed and VRAM** for the KV cache (a 4B model on a 6 GB GPU needs ~90 s for 6k tokens).

Tested on: Windows 11, i7-13620H, 32 GB RAM, **RTX 4050 6 GB**, Foundry Local 0.8.119, OpenClaw 2026.12.4, Node 26.14.0.

| Step | Result on the 6 GB laptop |
|------|---------------------------|
| Install Node / Foundry Local / OpenClaw | Works |
| Foundry Local chat + tool-capable model (`qwen2.5-1.5b`, `qwen3-4b`, `qwen2.5-coder-7b`) | Works for prompts up to ~6k tokens |
| `openclaw onboard`, `config set`, gateway start, `agents add` | Works |
| Full agent turn (`openclaw agent` / `openclaw tui`) | **Times out** with every model tried (prompt > model context limit) |

What to try on other setups: a newer Foundry Local / runtime that loads models with a larger context window, a model served by another OpenAI-compatible server with 32k+ context (for example Ollama or llama.cpp, with the same `custom-api-key` onboarding), or the cloud *Microsoft Foundry* plugin. Verify the limit before you start with the probe in Troubleshooting.

Rule of thumb (extrapolated, not verified):

| Your hardware | Suggested model alias | Expectation |
|---------------|-----------------------|-------------|
| NVIDIA/AMD GPU with 16 GB+ VRAM, or 32 GB+ unified memory | `qwen2.5-14b`, `qwen2.5-7b`, `qwen2.5-coder-7b` | Usable agent |
| 8-12 GB VRAM | `qwen2.5-7b` / `qwen3-4b` | Possible; keep tools minimal (see Troubleshooting) |
| 6 GB VRAM or CPU only | `qwen3-4b`, `qwen2.5-1.5b` | Foundry Local itself works; OpenClaw agent turns are very slow or time out |
| No suitable hardware | Use the cloud *Microsoft Foundry* plugin instead | See OpenClaw docs |

Check what you have:

```powershell
Get-CimInstance Win32_ComputerSystem | % { "RAM GB: " + [math]::Round($_.TotalPhysicalMemory/1GB,1) }
Get-CimInstance Win32_VideoController | select Name
nvidia-smi --query-gpu=name,memory.total --format=csv
```

---

## Section 0: Setup

### 0.1 Prerequisites

You need Windows 10/11 with PowerShell, `winget`, `git` and Python 3.10+.

OpenClaw requires a **patched Node.js: 24.22.1+ or 26.12.1+** (older Node, and Node 22/23/25, are rejected).

```powershell
winget install OpenJS.NodeJS --accept-package-agreements --accept-source-agreements
node --version
```

> If `winget` hangs waiting for an elevation (UAC) prompt, download the portable zip from <https://nodejs.org/dist/> (`node-v26.x.x-win-x64.zip`), extract it, for example to `D:\tools\node`, and add that folder to your user `PATH`.

### 0.2 Install Foundry Local

```powershell
winget install Microsoft.FoundryLocal
foundry --version
```

### 0.3 Install OpenClaw

```powershell
npm install -g openclaw
openclaw --version
```

npm may print a warning that install scripts were skipped; the CLI still works.

### 0.4 Pin the Foundry Local port

Foundry Local picks a **random port on every service start**. OpenClaw stores the URL in its config, so pin the port once:

```powershell
foundry service set --port 5273
foundry service restart
foundry service status
```

You should see `http://127.0.0.1:5273/`.

### 0.5 Pick, download and load a model

List models that fit your hardware. Prefer rows with `tools` in the *Task* column (OpenClaw needs tool calling) and a file size comfortably below your VRAM:

```powershell
foundry model list
```

Download and load one (example for a ~6 GB GPU; use `qwen2.5-14b` if you have 16 GB+):

```powershell
foundry model download qwen3-4b
foundry model load qwen3-4b
foundry service ps
```

`foundry service ps` prints the loaded model. Note its full **Model ID**, for example `qwen3-4b-cuda-gpu:2`; this is the id used in API calls and in the OpenClaw config.

> `foundry model load <alias>` may choose a variant that is not downloaded (for example TensorRT). If it says "model was not found locally", download and load the exact variant id shown by `foundry model list` (for example `qwen2.5-coder-7b-instruct-cuda-gpu:4`).

### 0.6 Smoke-test the endpoint

```powershell
$MODEL = "qwen3-4b-cuda-gpu:2"   # use the Model ID from `foundry service ps`
$body = @{ model = $MODEL; messages = @(@{ role = "user"; content = "Say hi in 5 words" }) } | ConvertTo-Json -Depth 5
(Invoke-RestMethod http://127.0.0.1:5273/v1/chat/completions -Method Post -Body $body -ContentType application/json).choices[0].message.content
```

Or with the OpenAI Python client (`pip install openai`):

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:5273/v1", api_key="not-needed")
r = client.chat.completions.create(
    model="qwen3-4b-cuda-gpu:2",
    messages=[{"role": "user", "content": "What model is this?"}],
)
print(r.choices[0].message.content)
```

---

## Section 1: Meet your OpenClaw agent

### 1.1 Onboard against Foundry Local

One non-interactive command points OpenClaw at the local server (Foundry Local needs no API key, but the flag is required, so pass any string):

```powershell
openclaw onboard --non-interactive --mode local `
  --auth-choice custom-api-key `
  --custom-base-url "http://127.0.0.1:5273/v1" `
  --custom-model-id "qwen3-4b-cuda-gpu:2" `
  --custom-provider-id foundry-local `
  --custom-compatibility openai `
  --custom-api-key "not-needed" `
  --secret-input-mode plaintext `
  --skip-channels --skip-search --skip-hooks --skip-ui --skip-health --accept-risk
```

Expect `Updated config: ~\.openclaw\openclaw.json` and `Workspace OK`. A "Windows detected, OpenClaw runs great on WSL2" notice is informational; native Windows works for this workshop.

### 1.2 Tune it for a small local model

Onboarding registers the model with a 128k context window and 32k max output, which does not match what Foundry Local models actually support. Correct it, enable lean mode (smaller tool payload) and raise the timeouts, because local prompt processing is slow:

```powershell
openclaw config set agents.defaults.experimental.localModelLean true
openclaw config set models.providers.foundry-local.models.0.contextWindow 32768 --strict-json
openclaw config set models.providers.foundry-local.models.0.maxTokens 2048 --strict-json
openclaw config set models.providers.foundry-local.timeoutSeconds 1800
openclaw config set agents.defaults.timeoutSeconds 1800
```

### 1.3 Start the gateway

The gateway is the server that runs your agents. Keep it running for the whole workshop. Run it in its **own terminal window**:

```powershell
openclaw gateway run
```

(Notebook users: it is started in the background by the next cell and its output goes to `gateway.log`.)

### 1.4 Meet your agent

In a **new terminal**:

```powershell
openclaw tui
```

Say hi:

```text
Hi
```

The agent starts a first-run ritual and learns who you are. For a one-shot, non-interactive check:

```powershell
openclaw agent --agent main -m "Say hi in one short sentence."
```

### 1.5 Behind the scenes: the workspace

The agent's memory, personality and skills are plain markdown files in `~\.openclaw\workspace`, re-read on every message:

| File | Purpose |
|------|---------|
| `SOUL.md` | Who the agent is: values, personality, tone |
| `IDENTITY.md` | Name, emoji, vibe |
| `USER.md` | What it learned about you |
| `AGENTS.md` | Operating manual: rules and procedures |
| `BOOTSTRAP.md` | First-run ritual (deleted after onboarding) |

```powershell
$ws = "$HOME\.openclaw\workspace"
Get-Content "$ws\IDENTITY.md", "$ws\SOUL.md"
```

Edit them, version-control them: that is the whole memory system.

---

## Section 2: Give it a task

In the TUI, ask:

```text
Use git clone to clone https://github.com/Mahdi-CV/open_type_faster, install its dependencies, and tell me how to run it
```

The agent uses shell tools to clone, inspect requirements and install packages. It does not just answer, it runs the commands.

---

## Section 3: Fix a bug

1. In a new terminal, run the app as the agent explained. Type for 30 seconds and look at the accuracy on the results screen. Something is off.
2. Ask the agent:

```text
There seems to be an accuracy bug in this open_type_faster app, can you help identify and fix?
```

It traces the logic, edits the code, and re-runs to verify.

### Optional: add a skill

A skill packages a behaviour into a reusable instruction. For example, a local `ocr-reader` skill that teaches the agent to send images to a **multimodal** model (requires a vision-capable model such as `qwen3-vl-4b`):

```powershell
openclaw skills install .\ocr-reader --agent main --force
openclaw skills info ocr-reader --agent main
```

Then `/reset` in the TUI and ask it to read an image. The skill does not add vision to the model; it teaches the agent how to use a capability the model already has. (Create your own skill folder with a `SKILL.md`; see the OpenClaw docs.)

---

## Section 4: Build a review panel (multi-agent)

| Agent | Job |
|---|---|
| **main** (coordinator) | Spawns the two reviewers in parallel and merges their reports |
| **performance** | Repeated work in loops, O(n²) patterns, needless re-computation |
| **readability** | Unclear names, dead code, long functions |

### Step 1: Add the reviewers

Each reviewer is just another agent with its own workspace. Delete its `BOOTSTRAP.md` to skip the first-run ritual.

```powershell
$ws = "$HOME\.openclaw\workspace"
foreach ($a in "performance", "readability") {
  openclaw agents add $a --non-interactive --workspace "$ws\$a"
  Remove-Item "$ws\$a\BOOTSTRAP.md" -ErrorAction SilentlyContinue
}
```

### Step 2: Let `main` spawn them

```powershell
openclaw config set agents.defaults.subagents.allowAgents '[\"performance\",\"readability\"]' --strict-json
openclaw config set tools.alsoAllow '[\"sessions_spawn\",\"sessions_yield\",\"subagents\"]' --strict-json
```

### Step 3: Teach `main` the Review Panel Protocol

Reviewers write findings to fixed files (a "file rendezvous"), so the coordinator never has to remember review text between turns. Rules belong in `AGENTS.md`; personality belongs in `SOUL.md`. Append the protocol once:

```powershell
$agents = "$HOME\.openclaw\workspace\AGENTS.md"
if (-not (Select-String -Path $agents -Pattern "Review Panel Protocol" -Quiet)) {
@'

## Review Panel Protocol

You coordinate two reviewer agents: "performance" and "readability". You review
NOTHING yourself. Reviewing the file inline is a FAILURE.

Each reviewer writes its findings to a file in the panel folder (PANEL = ~/panel):
- performance -> ~/panel/performance.md
- readability -> ~/panel/readability.md

You do NOT need to remember review text between turns. The files are the source
of truth. Every time you wake up, just check which files exist.

When the user asks you to "run the review panel" on a repo URL or a file path:

1. Resolve the target to a full file path. If given a repo URL, clone it into your
   workspace with exec and locate the target source file. If given a file path,
   use it as-is.

2. Prepare the output folder with exec (PowerShell):
     New-Item -ItemType Directory -Force ~/panel | Out-Null; Remove-Item ~/panel/*.md -ErrorAction SilentlyContinue

3. Spawn BOTH reviewers back to back, then yield once:
   a. Call sessions_spawn:
        agentId: "performance"
        context: "isolated"
        task: "Review <full path> for performance issues. Write findings to ~/panel/performance.md and reply with them."
   b. Call sessions_spawn:
        agentId: "readability"
        context: "isolated"
        task: "Review <full path> for readability issues. Write findings to ~/panel/readability.md and reply with them."
   c. Call sessions_yield with no parameters.

4. A completion event will wake you when a reviewer finishes. On EVERY wake:
   a. Run exec: (Get-ChildItem ~/panel/performance.md, ~/panel/readability.md -ErrorAction SilentlyContinue).Count
   b. If the count is 2, go to step 5 and MERGE.
   c. If the count is less than 2, call sessions_yield again with no parameters.
      Do not reply to the user yet.

5. MERGE (only when both files exist):
   a. Run exec: Get-Content ~/panel/performance.md and Get-Content ~/panel/readability.md
   b. Write ONE merged reply with a "Performance" section and a "Readability"
      section. Output it directly to the user. You are done. Do NOT yield again.

Rules:
- context MUST be "isolated" ("fork" will error across different agents).
- Spawn both reviewers before the first yield. Never review anything yourself.
- The files are the source of truth. Once both files exist, merge and finish.
'@ | Add-Content -Path $agents -Encoding utf8
  "Protocol added"
} else { "Protocol already present" }
```

### Step 4: Restart the gateway

The gateway loads agents and workspace files at startup. Stop it (Ctrl+C in its terminal) and run `openclaw gateway run` again. Then open a **fresh** TUI (`/exit`, `openclaw tui`); an old session reports `session file changed`.

### Step 5: Brief each reviewer

In the TUI, switch to each reviewer with `/agent performance` (then `/agent readability`) and give a one-job brief, for example:

```text
You are the performance reviewer. When given a file path, read the file and list only performance problems (repeated work in loops, O(n^2) patterns, needless recomputation) with line numbers and a suggested fix. Write the findings to ~/panel/performance.md and reply with them. Save these rules to your AGENTS.md.
```

Do the same for `readability` (names, dead code, long functions, `~/panel/readability.md`). Then `/agent main`.

### Step 6: Run the panel

`/reset` first (small context = fast local model), then:

```text
use git clone to clone https://github.com/Mahdi-CV/sloppy-sales then run the review panel on (the file to review is report.py).
```

`main` clones, spawns both reviewers in parallel, waits with `sessions_yield`, and merges the findings into one Performance / Readability review.

---

## Section 5: The challenge, close the loop with a Fixer

The panel only *advises*. Add a third agent that applies the findings and drives tests to green, using the buggy repo <https://github.com/Mahdi-CV/catch-the-bug>.

1. **Add and brief a Fixer.** Same recipe as Section 4:

```powershell
$ws = "$HOME\.openclaw\workspace"
openclaw agents add fixer --non-interactive --workspace "$ws\fixer"
Remove-Item "$ws\fixer\BOOTSTRAP.md" -ErrorAction SilentlyContinue
openclaw config set agents.defaults.subagents.allowAgents '[\"performance\",\"readability\",\"fixer\"]' --strict-json
```

Restart the gateway, open a fresh TUI, `/agent fixer`, and write a one-job brief: apply the reviewers' findings from `~/panel/*.md`, keep edits minimal and only in the file under review, never touch `tests/` or `verify.py`, re-run the tests, and save those rules to `AGENTS.md`. Then `/agent main`.

2. **Run the loop**, one job per turn:

```text
Run the review panel on https://github.com/Mahdi-CV/catch-the-bug (the file to review is typing_stats.py).
```

```text
Now spawn the fixer on the typing_stats.py you just reviewed so it applies the panel's findings and gets the tests green.
```

If `main` does not spawn the fixer reliably, add a short **Fixer Handoff Protocol** to its `AGENTS.md` (resolve the reviewed file path, `sessions_spawn` the `fixer` with `context: "isolated"` pointing at the two panel files and the file, `sessions_yield`, relay the report and do not yield again), then restart the gateway.

3. **Verify:**

```text
In the catch-the-bug repo, install requirements and run verify.py, then show me exactly what it prints.
```

Equivalent manual commands:

```powershell
pip install -r requirements.txt
python verify.py
```

`verify.py` has two gates: the tests must pass **and** the flagged perf/readability issues must be gone. Never edit the tests or `verify.py`; fix the module. (The original workshop printed a completion code for an on-site prize; that part does not apply outside the event.)

---

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `LLM request timed out` | The ~20k-token prompt is too slow for your hardware. Raise `models.providers.foundry-local.timeoutSeconds`, use a smaller prompt (below), a faster GPU, or a smaller model |
| `Context overflow: the system prompt ... exceed the model's context window` | `contextWindow` in the provider model entry is too small (needs at least ~24k); set 32768 |
| Foundry returns HTTP 500 on long prompts | The prompt exceeds the model's context limit (~8k on the tested build) or KV cache does not fit in VRAM. Probe your limit: send prompts of growing size to `/v1/chat/completions` (repeat a sentence 600, 1000, 1600 times) and note where it starts returning 500 |
| GPU stays at 100% after you abort a run | Foundry keeps processing the abandoned request; `foundry service restart` (if that hangs, stop the `Inference.Service.Agent` process by PID and run `foundry service start`) |
| Connection refused after restart | The port changed; pin it (step 0.4) |
| `Refusing to replace models.providers...models` | Use `--merge` or `--replace` with `openclaw config set` |
| `Could not parse ... as JSON for --strict-json` | Quote escaping differs by shell. The commands in this guide use `\"` (Windows PowerShell 5.1). In PowerShell 7 use plain quotes, for example `'["performance","readability"]'` |
| `model was not found locally` on `foundry model load` | Download the exact variant id first |

Shrinking the OpenClaw prompt (trade-offs for weak hardware): `openclaw config set tools.profile minimal` plus `tools.alsoAllow '["exec","read","write","edit"]'`. The multi-agent sections need the spawn tools, so keep `sessions_spawn`, `sessions_yield`, `subagents` in the allow-list there.

## Cleanup

```powershell
foundry model unload qwen3-4b
foundry service stop
```

Stop `openclaw gateway run` with Ctrl+C. To remove the agent state, delete `~\.openclaw`.
