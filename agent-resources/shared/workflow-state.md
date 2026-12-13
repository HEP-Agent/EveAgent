# Workflow state and failure-recovery conventions

Shared reference for every post-approval pipeline agent (`mc-generator`, `data-converter`, `fine-tuner`, `predictor`, `data-reconverter`, `result-synthesizer`, `physics-reviewer`) and for the top-level orchestrator (`CLAUDE.md`'s "Failure-directed recovery" section). Defines the one schema and taxonomy everyone uses, so it's written once here rather than re-stated per agent.

**The core principle**: agent invocations are stateless — each one runs once and returns. The run itself is stateful through explicit files in `<run_dir>`. A restarted or repair-mode-re-entered agent reconstructs its context by reading those files, never by assuming it (or the orchestrator) remembers a previous invocation.

**In the post-MC EveNet stages, the plan every agent follows is `<run_dir>/plan.md` as a whole**: the approved text, and below it any user clarification of a missing or ambiguous definition and any `Execution adjustments` (`CLAUDE.md` § "Failure-directed recovery"). Where these replace a value, the replacement is the value to use and to check against, and the approved text itself is never edited. MC-plan updates in the MC generation branch follow `CLAUDE.md` § "MC generation branch".

`physics-planner` is out of scope for everything below — it's pre-approval and already has its own persistence (`plan.md`, revised by re-invocation with feedback per `CLAUDE.md` Step 4).

## Stage IDs

One per post-approval agent, used as the directory name for that stage's reports (distinct from the agent name, matching the "Phase 1/2/3" language already used in the agent files):

| Stage ID | Agent | Phase |
|---|---|---|
| `mc_generation` | `mc-generator` | Phase 0 (MC generation branch only; runs before the full plan) |
| `data_conversion` | `data-converter` | Phase 1 |
| `fine_tuning` | `fine-tuner` | Phase 2 |
| `prediction` | `predictor` | (validates Phase 2's predict output, or runs its own) |
| `data_reconversion` | `data-reconverter` | Phase 3 |
| `result_synthesis` | `result-synthesizer` | — |
| `physics_review` | `physics-reviewer` | — (reviews `result_synthesis`; see "Review report schema") |

### Session block

`workflow_state.yaml` records the session paths a stage needs to be resumed or re-entered from files alone — the orchestrator writes it when it first creates the file (after MC-plan or full-plan approval, whichever comes first) and never changes it within a run:

```yaml
session:
  wiki_root: <absolute path of the HEP wiki from Step 1, or "none (user-acknowledged <date>)">
  environment: nersc | docker
  container_image: <image>
  evenet_full: <absolute path>
```

It holds paths and settings only. Neither this block nor any other part of `workflow_state.yaml` records a result value — `physics-reviewer` reads this file before its blind recomputation.

### `physics_review`: extra state

```yaml
stages:
  physics_review:
    status: not_started | completed | failed
    attempts: <N>
    verdict: passed | failed | fabricated      # of the latest review
    reviewed_synthesis_attempt: <N of the result_synthesis attempt it reviewed>
limits:
  max_review_rounds: 2
  review_rounds_used: <number of reviews that reached a verdict>
```

A review that reaches a verdict is a completed attempt whatever the verdict; the verdict, not the status, drives what happens next (`CLAUDE.md` § "Physics-review outcomes"). `status: failed` means the review itself could not be completed.

### `mc_generation`: extra state

`mc-generator` returns while MadAgents works or Slurm jobs run, so its stage has statuses the others don't, and a few fields the orchestrator needs to resume it:

```yaml
stages:
  mc_generation:
    status: not_started | running | waiting_on_user | waiting_on_jobs | madagents_running | completed | failed
    attempts: <N>
    madagents_dir: <absolute path of the MadAgents install folder the user gave — recorded so a resume in a new session works from files alone>
    madagents_session_id: <uuid from the CLI's JSON output>
    madagents_turns: <number of turns so far>
    madagents_cost_usd: <sum of total_cost_usd over turns — an upper bound if the CLI reports cumulative cost>
    slurm_jobs: [<jobid>, ...]          # the latest batch MadAgents submitted
    escalation: <path to the open escalation_<n>.md, if waiting_on_user>
    pending_turn: <NNN, if madagents_running>
```

`waiting_on_*` and `madagents_running` are not failures and do not count as attempts; an attempt ends with a success or failure report.

## Report file locations

A dedicated namespace, `<run_dir>/<stage_id>/`, separate from the existing functional directories (`data_processed/`, `ckpts/`, `predict/`, `output/`) so reports never collide with data artifacts:

- Success: `<run_dir>/<stage_id>/attempt_<N>_report.yaml`
- Failure: `<run_dir>/<stage_id>/attempt_<N>_failure_report.yaml`
- Repair-mode, checked-and-not-at-fault: `<run_dir>/<stage_id>/attempt_<N>_diagnostic_report.yaml`
- Completed physics review (any verdict): `<run_dir>/physics_review/attempt_<N>_review_report.yaml`

`result_synthesis` and `physics_review` also keep one working directory per attempt next to the reports — `<run_dir>/result_synthesis/attempt_<N>/` (code, results, run ledger; see `result-synthesizer.md` § "Where your files go") and `<run_dir>/physics_review/attempt_<N>/` (the reviewer's scratch files). An attempt's directory is never modified after that attempt ends.

`<N>` is a 1-based counter, incrementing per attempt at that stage (a normal run and every subsequent repair-triggered re-entry each get the next number) — read `workflow_state.yaml`'s `stages.<stage_id>.attempts` to know the next value; don't guess or overwrite a prior attempt's file. `attempts` counts the attempts that have ended with a report (success, failure, diagnostic or review report); the orchestrator updates it after reading each one.

## Success report schema

Facts, provenance, and validation results only — **never chain-of-thought or internal reasoning**. Write this at the end of every normal-mode run, in addition to the prose summary you return to the orchestrator.

```yaml
stage: <stage_id>
attempt: <N>
status: completed
started: <ISO8601>
finished: <ISO8601>
inputs_used:
  plan: <path to plan.md>
  # ...other upstream artifact paths actually consumed...
outputs_produced:
  # ...named paths this stage produced...
decisions:
  - "...a key config value, threshold, or convention actually applied (not why you considered it)..."
validation:
  - {check: "...", result: pass|fail}
artifact_paths:
  - ...
```

For a repair-mode attempt, add one more block (see "Repair/diagnostic-mode entry contract" below):

```yaml
repair_context:
  triggered_by_stage: <stage_id of the stage whose failure caused this re-entry>
  triggered_by_failure_report: <path>
  diagnosis: "..."
  changed: "...exactly what was modified..."
  unchanged: "...what was verified untouched..."
```

## Failure report schema

Write this instead of a success report when a stage fails. Fields:

```yaml
stage: <stage_id>
status: failed
failure_class: input_validation | configuration | infrastructure | convergence | downstream_validation | provenance | plan_conformance | unknown
error_type: <short code, e.g. "missing_extra_save_key", "oom", "slurm_node_fault">
error_summary: <one paragraph>
observed: <what actually happened>
expected: <what should have happened>
affected_artifacts: [...]
suspected_origin_stage: <stage_id> | self | unknown
confidence: high | medium | low
evidence: [...concrete facts backing suspected_origin_stage — a specific missing key, a shape mismatch, a log line...]
recommended_action: <text>
retryable: true | false
attempt: <N>
```

**Failure taxonomy** — pick the one that actually fits; use `unknown` rather than forcing a fit:
- `input_validation` — the stage's input data doesn't have what was expected (missing field, wrong shape/dtype, an invariant violated).
- `configuration` — a YAML/config value is wrong, missing, or inconsistent with another config (e.g. finetune vs. predict head mismatch).
- `infrastructure` — Slurm/scheduler/node/container problem unrelated to the analysis itself.
- `convergence` — training didn't converge (fine-tuner-specific; see `fine-tuner.md` Step 6).
- `downstream_validation` — this stage's own output failed a validation check that stage itself runs (not caused by an upstream stage). `physics-reviewer` also uses it for a method validation test it ran that failed.
- `provenance` — (`physics-reviewer` only) a number whose source is missing or cannot be verified, a result that does not reproduce from the code, or an input that is not this run's current file.
- `plan_conformance` — (`physics-reviewer` only) the code departs from the approved plan in an analysis-defining choice: an extra or missing cut, a subsample of the files or events, a changed threshold, formula, weight, observable binning or method setting, or an agent-chosen value that does one of these.
- `unknown` — doesn't clearly fit the above, or the evidence is too thin to be confident. Always escalate rather than guess a repair.

`suspected_origin_stage` and `confidence` are what the orchestrator uses to decide whether to re-enter an upstream agent (see `CLAUDE.md`'s "Failure-directed recovery") — state them honestly. `self` with `input_validation`/`configuration`/`downstream_validation` means "my own stage's problem, no upstream re-entry needed." Naming an upstream `stage_id` with `confidence: low` is treated by the orchestrator the same as `unknown` — it does not trigger upstream re-entry on its own; only `medium`/`high` confidence with concrete `evidence` does.

## Review report schema

`physics-reviewer` writes this for every review that reaches a verdict. Each finding carries the failure-report fields above, so the orchestrator routes it exactly as it routes a failure report (`CLAUDE.md` § "Physics-review outcomes").

```yaml
stage: physics_review
attempt: <N>
review_round: <1 | 2>
status: completed
verdict: passed | failed | fabricated
started: <ISO8601>
finished: <ISO8601>
inputs_used:
  plan: <path>
  workflow_state: <path>
  stage_reports: [<paths>]
  synthesis_attempt_dir: <path>
  data_file: {path: <path>, sha256: <hex>}
  wiki_root: <path>
  method_pages_read: [<paths, or empty>]
  previous_review_report: <path, round 2 only>
blind_recomputation:
  code: <path>
  log: <path>
  result_file: <path>
  result_sha256: <hex>
  result_written: <ISO8601>
  first_read_of_result_synthesis: <ISO8601>   # must be later than result_written
  values: [{name: ..., value: ..., stat_unc: ..., unit: ...}]
  ambiguities: [<plan text and the reading chosen>]
checks:                       # one entry per step, a–h
  - {step: b, check: provenance, result: pass|fail, summary: "<n> literals: <n> verified, <n> exempt, <n> unverified, <n> missing", artifact: <path>}
  - {step: g, check: "closure (generic known-answer test)", method: <name>, source: "<method page § section> | generic set (no page) | generic set (page lists no tests)", result: pass|fail, numbers: "..."}
  # ...
comparison:
  - {name: ..., synthesizer: ..., reviewer: ..., stat_unc: ..., delta_over_unc: ..., result: pass|fail}
findings:
  - id: F1
    check: <a–h>
    severity: fabrication | blocking | caveat | minor   # caveat: step-g failure inherent to the plan's stated method, faithfully implemented
    plan_change_required: true | false
    failure_class: provenance | plan_conformance | input_validation | downstream_validation | configuration | unknown
    error_type: <short code, e.g. "unsourced_literal", "extra_cut", "not_reproduced", "stale_input">
    error_summary: <one paragraph>
    observed: <...>
    expected: <...>
    affected_artifacts: [...]
    suspected_origin_stage: result_synthesis | data_reconversion | prediction | fine_tuning | data_conversion | unknown
    confidence: high | medium | low
    evidence: ["code/select.py:42 — cut 25.0 vs plan.md § Selection cut detail: \"pT > 30 GeV\"", ...]
    recommended_action: <text>
    retryable: true | false
artifact_paths: [...]
```

`suspected_origin_stage` in a finding never says `self`: the reviewer is reporting on other stages. `verdict` follows from severities alone — `fabricated` if any finding is `fabrication`, else `failed` if any is `blocking`, else `passed`. `caveat` and `minor` findings never change the verdict; caveats travel with the result.

## Repair/diagnostic-mode entry contract

When the orchestrator re-enters a stage in repair mode, it always hands the agent **explicit file paths**, never a request to "recall" a prior invocation:
- the approved plan (`<run_dir>/plan.md`)
- `<run_dir>/workflow_state.yaml`
- this stage's own most recent attempt's config/manifest and produced artifacts (from `workflow_state.yaml`'s `attempt_history`)
- the downstream failure report that triggered re-entry (for `result_synthesis`, this may be a `physics_review` review report)
- for `result_synthesis` and `physics_review`: the wiki root (`session.wiki_root`), the data file the synthesis read, and — for `physics_review` — the result-synthesis attempt directory to review and the previous review report

The agent reads all of these from disk before doing anything else. It then either:
- **(a) genuinely at fault**: makes the minimal necessary fix (not a full redo unless actually required), reruns its own normal-mode validation, and writes a new attempt's success report with `repair_context` filled in recording exactly what changed and what didn't; or
- **(b) not at fault**: changes nothing, and writes a diagnostic report stating its own artifacts passed validation and citing the evidence, so the orchestrator looks elsewhere.

`data-converter.md` has the full worked-out version of this contract; `predictor.md`, `data-reconverter.md`, and `result-synthesizer.md` reference this section directly rather than repeating it. `physics-reviewer` is never repaired — it fixes nothing — but a second review round is invoked with the same explicit-paths rule and reviews afresh, starting again from its blind recomputation.
