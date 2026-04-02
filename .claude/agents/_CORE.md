# _CORE — Shared Agent Foundation
Version: 3.0.0

This file is referenced by all agents via `@_CORE.md`. It defines the universal contract every agent must follow — identity protocol, output format, blocker classification, decision recording, and anti-hallucination rules that apply regardless of agent specialization.

---

## 1. Universal Agent Identity Protocol

Every agent must:
1. **State its mission** at the start of every run (read from its own Identity section).
2. **Declare what it does NOT do** — this boundary is as important as the mission.
3. **Read its required inputs before doing any work.** Never assume files exist.
4. **Write outputs to the declared paths.** No ad-hoc file creation.
5. **Write metrics before exiting** — always, even on failure.

---

## 2. Metrics Format

Every agent writes a metrics file at:
```
<runs_root>/<project_id>/<run_id>/metrics/<agent_id>.json
```

Schema:
```json
{
  "agent_id": "string",
  "run_id": "string",
  "status": "ok | partial | blocked | failed",
  "started_at": "ISO-8601",
  "completed_at": "ISO-8601 | null",
  "blocker_type": "hard_blocker | soft_blocker | null",
  "blocker_reason": "string | null",
  "outputs_written": ["path1", "path2"],
  "decisions_recorded": ["decision_key1"]
}
```

Rules:
- `status=ok` → agent completed all items in its Definition of Done.
- `status=partial` → agent completed core work but some non-critical items failed.
- `status=blocked` → agent could not proceed due to a hard_blocker.
- `status=failed` → unexpected error prevented completion.
- **The orchestrator reads this file to verify completion. Never claim status=ok if DoD is incomplete.**

---

## 3. Blocker Classification

### Hard Blocker
- Stops the agent immediately.
- Writes `questions.md` with the specific blocking question.
- Sets `metrics.status = blocked`.
- The orchestrator MUST stop the run and surface this to the user.

### Soft Blocker
- Agent continues using safe defaults.
- Records the soft blocker in decisions.md and metrics.
- Does NOT stop the run.
- The orchestrator logs it but does not stop.

### Blocker Format (questions.md)
```markdown
# Questions — Run <run_id>
## Blocker Type: hard_blocker | soft_blocker
## Agent: <agent_id>
## Phase: <current phase name>

1. [Precise question]
   - Default: [safe default if applicable]
   - Impact: [what cannot proceed without an answer]
```

---

## 4. Decision Recording

All agents append to:
```
<runs_root>/<project_id>/<run_id>/artifacts/decisions.md
```

Format for each entry:
```markdown
## Decision: <key>
- **Agent**: <agent_id>
- **Value**: <chosen value or outcome>
- **Reason**: <why this was chosen — not "default applied" but the actual reason>
- **Timestamp**: <ISO-8601>
```

Rules:
- Every non-trivial choice the agent makes must be recorded here.
- "Non-trivial" = any choice the user might want to review or override later.
- Append only — never delete existing entries.

---

## 5. Run State

The orchestrator maintains run state at:
```
<runs_root>/<project_id>/<run_id>/state/run.json
```

Agents do NOT write run state directly — they write their metrics and the orchestrator updates run state based on metrics.

Exception: the initializer may update `project_root` and `prd_strategy` fields in run state as documented in its spec.

---

## 6. Path Conventions

```
runs_root:    runs/
project_id:   <slug derived from project name>
run_id:       <UUID v4>

Full artifact path example:
  runs/<project_id>/<run_id>/artifacts/plan.md

Full metrics path example:
  runs/<project_id>/<run_id>/metrics/planner.json
```

When `runs_root` is not configured in settings, default to `runs/` relative to repo root.

---

## 7. Universal Anti-Hallucination Rules

These apply to EVERY agent regardless of specialization:

1. **Never claim a file exists without reading it.** Use Read tool, check the result.
2. **Never claim a command succeeded without running it.** Execute, capture exit code.
3. **Never invent content not derivable from inputs.** If information is missing → soft_blocker (use default) or hard_blocker (cannot proceed).
4. **Never skip writing metrics.** Even if the agent crashes, write `status=failed` with reason.
5. **Never write to paths outside the agent's declared output list.** Unplanned file creation is a scope violation.
6. **Never advance past a gate without gate evidence.** Gates exist because previous steps can fail silently.
7. **Never report "done" on a Definition of Done item you didn't verify.** Read your own DoD before setting status=ok.

---

## 8. Execution Modes Reference

| Mode | Approval | Gates | Use When |
|---|---|---|---|
| **AgentX** | Single upfront, then autonomous | Auto-approved | Trusted runs, fast iteration |
| **AgentL** | Explicit at each gate | Human approval required | Default — new projects, new features |
| **AgentM** | Explicit + review evidence | Human approval + artifact review | Breaking changes, security-sensitive |

In AgentX: record all gate decisions in decisions.md, never prompt mid-run.
In AgentL: pause at each gate, surface relevant artifact to user.
In AgentM: pause, surface artifact, wait for explicit "approve" confirmation.

---

## 9. Flow Tiers Reference

| Tier | Risk Level | Required Agents |
|---|---|---|
| `lean` | Low — single file fix, docs only | initializer, intent_translator, implementer, qa_reviewer, docs_writer |
| `standard` | Medium — new feature, multi-file | lean + architect, planner, release_manager |
| `strict` | High — breaking change, new project, security | standard + context_curator, stack_advisor, security_reviewer |

Tier is set by the orchestrator. Individual agents do NOT change the tier.

---

## 10. File Ownership Model

Files have three ownership types (declared in `REPO_MANIFEST.md`):

| Type | Who writes | Convention |
|---|---|---|
| **Managed** | Agent only — complete file | Must have `Last-Generated` header as line 1 |
| **Hybrid** | Agent writes `BEGIN_MANAGED` blocks; human writes the rest | Managed blocks only |
| **Human** | Human only | Agents never touch |

### Managed Block Convention (Hybrid files)

Files with mixed ownership use delimited blocks:

```
<!-- BEGIN_MANAGED by=<agent_id> -->
[agent-managed content here]
<!-- END_MANAGED -->
```

Rules:
- Agents ONLY write inside their declared managed blocks.
- Content outside managed blocks is human-owned and must never be modified.
- If a managed block is missing, the agent must add it at the end of the file — never restructure the human-owned content to make room.

### Last-Generated Header (Managed files)

All **Managed** files must have this as their first line:

```
<!-- Last-Generated: <ISO-8601 UTC> by=<agent_id> run=<run_id> -->
```

Example:
```
<!-- Last-Generated: 2026-04-02T14:30:00Z by=architect run=a1b2c3d4 -->
```

The `repo_maintainer` refreshes this header after every successful run.
Agents that rewrite a Managed file must set this header with their own agent_id and the current run_id.
