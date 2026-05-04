---
name: hermes-delegation-core
description: Core delegation engine for Hermes — chunking, error handling, timeout guidelines, survival/recovery, and fallback chains. Adapted from OpenClaw DELEGATION_CORE + CHUNKING + DELEGATION-SURVIVAL protocols.
version: 1.0.0
author: Hermes Agent (adapted from Charon/OpenClaw)
license: MIT
metadata:
  hermes:
    tags: [delegation, subagent, chunking, recovery, orchestration]
    related_skills: [subagent-driven-development, hermes-project-framework, model-routing, subagent-briefing, delegation-verify]
---

# Hermes Delegation Core

Adapted from OpenClaw's DELEGATION_CORE, CHUNKING, and DELEGATION-SURVIVAL protocols.
Model-agnostic — works with any Hermes provider.

## Chunking Protocol

### Hard Limits Per Delegation

| Metric | Limit | Rationale |
|--------|-------|-----------|
| Tool calls | ≤5 per chunk | Prevents context overflow |
| Files read | ≤3 per chunk | Keeps focus narrow |
| Lines changed | ≤200 per chunk | Reviewable diffs |
| Time budget | ≤10 min per chunk | Prevents drift |

### Chunking Rules

1. **Scope BEFORE delegate** — never delegate a vague task
2. **One concern per delegation** — no mixing "implement X and also refactor Y"
3. **Provide pre-digested context** — subagent should NOT need to explore to understand the task
4. **Include verification criteria** — "Done when" checklist in every delegation
5. **If task exceeds limits** — split into sub-tasks, delegate each independently

### Chunking Template

```
TASK: [one-sentence description]
FILES: [exact paths, max 3]
TOOLS: [toolsets needed]
DONE WHEN:
- [ ] criterion 1
- [ ] criterion 2
CONTEXT:
[pre-digested relevant code snippets, API signatures, constraints]
```

## Timeout Error Classification (Critical Distinction)

A timeout is NOT a single error type. The delegate_tool.py heartbeat mechanism
distinguishes two fundamentally different timeout scenarios — treating them the
same causes the "provider issues → implement directly" premature fallback:

### The Two Timeout Types

| Category | Heartbeat State | Meaning | Retry? |
|----------|----------------|---------|--------|
| **hard_timeout** | Child was making iteration progress; wall clock expired | Slow but working — retry may succeed | YES — with extended timeout |
| **stale_timeout** | Heartbeat broke (≥5 stale cycles, 150s no progress) | Child genuinely stuck on one call — retry wastes time | NO — diagnose first |

The stale detection (`_HEARTBEAT_STALE_CYCLES=5 × _HEARTBEAT_INTERVAL=30s = 150s`)
already exists in the code but was not being surfaced. This distinction is the
difference between "retry might work" and "something is broken."

### The Result Dict Fix

When a timeout occurs, the result dict MUST include these fields (delegate_tool.py:1213-1229):

```
error_category: "hard_timeout" | "stale_timeout"
last_activity: {tool, iteration, stale_cycles}
suggestion: "retry" | "diagnose"
```

Without these fields, the parent LLM has no basis for any decision other than
"provider issues → implement directly." This is not a prompting problem — it is
an information-gap problem.

### Pi Hardware Timeout Adjustment

DEFAULT_CHILD_TIMEOUT=300s is too short for Pi hardware doing real work
(compilation, file I/O, model inference). Raise to 600s in config:

```yaml
delegation:
  child_timeout_seconds: 600
```

## Timeout Guidelines

| Task Type | Timeout (Pi) | Fallback |
|-----------|---------|----------|
| Simple file edit | 90s | Retry once |
| Code implementation (1-3 files) | 300s | Retry with extended timeout (600s) |
| Research / web search | 120s | Retry with different provider |
| Analysis / review | 180s | Retry once |
| Multi-file refactor | 600s | Split into smaller chunks |
| **Long-running / Pi** | **600s** | Chunk only |

## Fallback Chains

When a delegation fails:

### Recoverable Errors (hard_timeout, rate limit, transient API)
```
1. If hard_timeout: retry with extended timeout (2× or 900s cap), 1 retry max
2. If rate limit: wait, then retry with backoff
3. If transient API error: retry once with same model
4. If still fails: switch to fallback model
5. Report to user with error_category and suggestion
```

### Stale Timeout (do NOT retry blindly)
```
1. Check last_activity — what tool was the child stuck on?
2. Check iteration count — did it get stuck early (likely bug in approach)?
3. Classify as: "child bug" (stuck early, low iteration) or "provider bug" (stuck late, high iteration)
4. Fix context/briefing and re-delegate, or escalate to user
5. NEVER retry a stale_timeout with the same context — it will stick again
```

### Non-Recoverable Errors
```
1. Analyze failure output
2. Fix context/briefing
3. Re-delegate with corrected context
4. If still fails: try different model
5. If still fails: report to user with diagnosis
```

## Architectural Review Pattern: Parallel Tech Lead + SE Review

For non-trivial architectural decisions, run two parallel subagent reviews with
different mandates rather than making a single-perspective judgment call:

### Pattern
```
delegate_task → Tech Lead subagent (role=leaf, toolsets=[terminal,file,web])
                 Goal: Architecture, priorities, sequencing, risks

delegate_task → SE subagent (role=leaf, toolsets=[terminal,file])
                 Goal: Concrete code changes, locations, edge cases, verification
```

### Who Does What
| Question | Tech Lead | SE |
|----------|-----------|----|
| Is the approach correct? | ✓ | ✓ |
| Correct priority/sequence? | ✓ | — |
| What are the architectural risks? | ✓ | — |
| What exactly changes, where? | — | ✓ |
| What breaks and how to verify? | — | ✓ |
| Edge cases for retry logic? | — | ✓ |

### Critical Finding: Layer 3 reframing
When the Tech Lead identifies that an entire layer of a proposed solution is
"architectural theater" (promising LLM self-correction without giving it
actionable data), the SE verdict takes precedence on what to actually implement.
A system prompt protocol is ineffective when the result dict has no fields for
it to act on. Sequence: data first, then prompting.

## Parallel Review Anti-Patterns

- Don't run TL and SE in series — run parallel, synthesize after
- Don't let TL approve Layer 3 if SE says "no code wiring exists for the skills it assumes"
- Don't skip SE edge-case analysis — retry logic has credential lease and
  heartbeat-thread-bleed edge cases that are not obvious from the architecture
- Don't sequence prompting fixes before data-layer fixes — prompting cannot
  compensate for missing information

## Delegation Survival (Post-Reset Recovery)

After a context reset or session restart:

### Step 1: Detect Active Subagents

Check for progress files and checkpoint state:

```bash
# If using hermes-project-framework
ls ~/.hermes/projects/*/tasks/*.md 2>/dev/null

# Check for checkpoint files (if using checkpointing)
ls ~/.hermes/checkpoints/*.json 2>/dev/null

# Alternative: Check project task files directly
find . -name "*.md" -path "*/tasks/*" 2>/dev/null
```

**Note:** These paths assume `hermes-project-framework` is installed. Adjust paths if using custom project tracking.

### Step 2: Assess State

For each active task, determine status:

| State | Meaning | Action |
|-------|---------|--------|
| **DONE** | Task completed, output verified | Mark complete, move on |
| **RUNNING** | Subagent still active | Wait or poll |
| **GLITCHING** | Partial output, errors | Re-delegate with recovery context |
| **ORPHANED** | No output, no activity | Re-delegate from scratch |

### Step 3: Recovery Delegation

For GLITCHING/ORPHANED tasks, provide recovery context:

```
RECOVERY DELEGATION:
This task was previously delegated but failed/lost.
Previous attempt produced: [partial output if any]
Known issue: [what went wrong]
Fix approach: [corrected instructions]
Original task: [original spec]
```

## Integration with Hermes Tools

### delegate_task Parameters

| Parameter | Purpose | When to Customize |
|-----------|---------|-------------------|
| `goal` | Task description | Always — be specific |
| `context` | Pre-digested background | Always — no blank-slate tax |
| `toolsets` | Available tools | Match to task type |
| `max_iterations` | Tool call limit | Use ≤50 for chunked tasks |
| `model` | Model override | Use model-routing skill |

### Progress Tracking

Write progress to project task files:
```bash
# After delegation completes (if using hermes-project-framework)
bash ~/.hermes/projects/scripts/task-update.sh <task-file> done
```

**Note:** The `hermes-project-framework` scripts are optional. If not installed, track progress via todo tool or file-based checkpoints in your project directory.

## Delegation Auth Diagnostic Checklist

When `delegate_task` fails with "no API key found" or silent exit, follow this order — skipping steps leads to wasted time:

### Step 1: Check delegation provider in config.yaml
```bash
cat ~/.hermes/config.yaml | python3 -c "
import sys, yaml
cfg = yaml.safe_load(sys.stdin)
d = cfg.get('delegation', {})
print('provider:', d.get('provider'))
print('base_url:', d.get('base_url'))
print('api_key env var:', d.get('api_key') or 'NOT SET')
"
```

### Step 2: Check auth.json credential pool (authoritative source)
```bash
cat ~/.hermes/auth.json | python3 -c "
import sys, json
auth = json.load(sys.stdin)
pool = auth.get('credential_pool', {})
for name, creds in pool.items():
    for c in creds if isinstance(creds, list) else [creds]:
        src = c.get('source','')
        has_key = bool(c.get('access_token'))
        print(f'{name} | {c.get(\"label\",\"\")} | {src} | key={has_key}')
"
```

### Step 3: Verify the env var actually exists in shell
```bash
env | grep -E 'NVIDIA_API_KEY|ZAI_API_KEY|OPENAI_API_KEY|DELEGATION_API_KEY'
```

### Step 4: Cross-reference
- `source: env:VAR_NAME` in auth.json means the env var MUST be set in the current shell session
- If the env var is absent but `access_token` is present in auth.json → the key was added manually or from a different session, not from the env
- `auth.json` is the credential *pool*, but `config.yaml` `delegation.api_key` is the *delivery* mechanism — a missing env var breaks the delivery even with a pooled credential

### Step 5: HTTP API ≠ ACP transport
A provider with a working HTTP REST API (e.g., `morpheus` proxy at localhost:8083) **cannot** drive `delegate_task` without an ACP-compatible subprocess transport layer. These are separate protocols:
- `delegate_task` → ACP subprocess over stdin/stdout
- `morpheus-proxy` → HTTP REST API

### Step 6: Known working fallback options
| Provider | Status | How to enable |
|----------|--------|---------------|
| `nvidia` | Needs env `NVIDIA_API_KEY` | Set persistently or add `api_key` directly to `config.yaml` |
| `zai` | Needs env `ZAI_API_KEY` | Same as above |
| `copilot` | `gh auth token` in pool, `gh` CLI installed | Add `providers.copilot` to `config.yaml` |
| `morpheus` | API key available but wrong transport | ACP bridge needed (not available) |

## Delegation Provider Inheritance Bug (Known Issue)

**Symptom:** Subagents fail with `copilot-acp` errors despite delegation config saying `nvidia` or `zai`:
```
Error: Could not start Copilot ACP command 'claude'. Install GitHub Copilot CLI or set HERMES_COPILOT_ACP_COMMAND/COPILOT_CLI_PATH.
Provider: copilot-acp  Model: glm-5.1
Endpoint: https://api.z.ai/api/coding/paas/v4
```

**Root cause:** `delegate_task` inherits the parent session's runtime provider resolution rather than respecting `delegation.provider`/`delegation.model` from config.yaml. When the parent session uses `zai`, the subagent may be resolved to `copilot-acp` transport (a Hermes provider resolution bug — the parent's provider gets mapped to the wrong transport type).

**Diagnosis steps:**
1. Check request dumps in `~/.hermes/sessions/request_dump_*.json` — look for `Provider:` in the subagent's system prompt
2. If it shows `copilot-acp` but config says `nvidia` or `zai` → hit this bug
3. The endpoint URL in the dump reveals the actual provider being used (e.g. `api.z.ai` = zai, `integrate.api.nvidia.com` = nvidia)

**Workaround:** Set `delegation.provider` and `delegation.model` to match the parent session's working provider:
```bash
hermes config set delegation.provider zai
hermes config set delegation.model glm-5.1
```
This way, even if inheritance kicks in, the subagent uses a working provider instead of falling into copilot-acp.

**Not affected:** Explicit `model` overrides in `delegate_task()` calls (e.g. `model={"model": "qwen3-coder-480b", "provider": "morpheus"}`) bypass this inheritance.

## Red Flags

- Never delegate without "Done when" criteria
- Never retry a non-recoverable error with the same context
- Never let a subagent modify files outside its scope
- Never assume a subagent has prior session context
- Never skip recovery assessment after a reset
- Never assume an HTTP API provider can be used for delegation without ACP transport
- Never assume delegation config provider/model will be respected — check request dumps if subagents fail with unexpected provider errors
