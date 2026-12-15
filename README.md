# EveAgent: Physics-Analysis Agents for EveNet

EveAgent is an agentic AI pipeline for [Claude Code](https://claude.com/claude-code) that plans and runs physics analyses on top of [EveNet](https://arxiv.org/abs/2601.17126), a foundation model for collider-physics event data. Eight coordinated subagents take a plain-language physics request through planning, optional Monte Carlo generation (via [MadAgents](https://github.com/MadGraphTeam/MadAgents)), data conversion, fine-tuning, prediction, export, observable computation, and an independent review of the result. No conversion, training or generation job runs before you have approved the plan. When Monte Carlo is generated there are two approvals: the MC plan, then the full plan on the generated samples.

- **EveAgent paper**: *Agentic AI for Automated Foundation Model Analysis in HEP*, arXiv:2612.19233
- **EveNet paper**: [Nature Machine Intelligence (2026)](https://doi.org/10.1038/s42256-026-01322-9), [arXiv:2601.17126](https://arxiv.org/abs/2601.17126)
- **EveNet docs**: https://evenet-hep.github.io/EveNet-Full/
- **EveNet-Full repo**: https://github.com/EveNet-HEP/EveNet-Full
- **HEP wiki** (the knowledge base the agents read): https://github.com/HEP-Agent/HEP-agent-memory

## Install

Two repositories sit side by side: this one, cloned as the `.claude/` folder of the folder you open Claude Code in, and the HEP wiki, cloned next to that folder.

```
<work area>/
  <analysis folder>/         open Claude Code here
    .claude/                 this repository
  HEP-agent-memory/          the HEP wiki
```

### 1. This repository

This repo's own root is `.claude/` — clone it directly there, not into a subfolder (`CLAUDE.md`, `agents/`, and `agent-resources/` all need to sit immediately under `.claude/` for Claude Code to find them). From the analysis folder:

```bash
mkdir -p .claude
git clone https://github.com/HEP-Agent/EveAgent.git .claude
```

`.claude/CLAUDE.md` is auto-loaded as project context every session — no invocation needed. `.claude/agents/*.md` are auto-discovered as custom subagents (each file must be a direct child of `agents/`, not nested).

### 2. The HEP wiki

Clone the wiki next to the analysis folder, never inside it:

```bash
cd ..        # from the analysis folder
git clone https://github.com/HEP-Agent/HEP-agent-memory.git
```

Claude can also do this for you during setup. Inside the analysis folder, Claude Code would load the wiki's own `CLAUDE.md`, whose rules contradict this pipeline's, and the wiki's records of earlier analyses would be within reach of any project-wide search. See [The HEP wiki](#the-hep-wiki) below for what the wiki is used for.

### 3. The W&B API key

**Before starting a Claude Code session, export your W&B API key in your shell** — add this to `~/.bashrc` (or equivalent persistent shell profile) and open a new shell, rather than exporting it just for one terminal session:

```bash
export WANDB_API_KEY="<your key from https://wandb.ai/authorize>"
```

Do this **before** launching `claude`, not during a session. Claude Code's own permission layer blocks any Bash command it runs that contains a literal secret-looking string, so if the key isn't already in the environment `claude` inherits when it starts, there is no way to type it into a command later without hitting that block — e.g. a job submission needing `export WANDB_API_KEY=... && sbatch ...` in one command is blocked outright, for both the orchestrator and the `fine-tuner` subagent, with no override available from inside the session. Setting it beforehand means every subprocess the session runs (including all of `fine-tuner`'s job submissions) inherits it automatically via normal process environment inheritance — the literal value never needs to appear in any command text, matching how the job templates already expect it (`${WANDB_API_KEY:?...}`, read from the environment, never from a file).

### 4. EveNet

EveNet-Full, the container image and the pretrained weights don't need to be installed beforehand. At the start of a session Claude asks whether to use an existing EveNet-Full checkout or to clone a fresh one, checks the container image and the weights, and follows `agent-resources/setup/setup.md` for whatever is missing.

### 5. MadAgents (only for Monte Carlo generation)

If samples have to be generated, install [MadAgents](https://github.com/MadGraphTeam/MadAgents) with its folder install (see the MadAgents README). The resulting folder has `madagents.sh` at its top level; Claude asks for the path of this folder. The MadGraph installation and its environment belong to that install, not to this pipeline.

## Usage

Open Claude Code in the analysis folder and describe the physics analysis you want:

> "I want to measure the spin-density matrix elements of the photon in Bs1 → B* γ decays using my ROOT ntuples at /path/to/data"

If the samples don't exist yet, say so: Claude then plans and runs the Monte Carlo generation first. Complete requests are shown under [Examples](#examples).

At the start of a session Claude asks for what it can't detect from the filesystem: the environment (NERSC/Shifter or Docker), the EveNet-Full path (or a fresh install), the container image, the W&B project, the NERSC account, the location of the HEP wiki and the memory mode of the run (see [The HEP wiki](#the-hep-wiki)), and, when samples have to be generated, the MadAgents folder.

Claude will then walk the pipeline below automatically. You'll see one plan to review and approve (two when Monte Carlo is generated); everything else runs unattended from there, unless the plan turns out to leave a definition missing or ambiguous, a failure can't be recovered automatically, or (when Monte Carlo is generated) MadAgents raises a question the plan doesn't answer.

## Examples

The requests below are those of the two benchmarks of the EveAgent paper, edited for language and with system paths replaced by placeholders. The first request uses the public [EveNet-TT2L-QuantumCorrelation](https://huggingface.co/datasets/Avencast/EveNet-TT2L-QuantumCorrelation) dataset. The second request uses background samples that were generated beforehand, in separate runs of the Monte Carlo generation.

<details>
<summary>Quantum entanglement in dileptonic top-quark pair production (existing samples)</summary>

```text
I want to study quantum entanglement in ttbar production in the dilepton
final state. The inputs are the files of the EveNet-TT2L-QuantumCorrelation
dataset from Hugging Face, in <data>/. The train, val and test samples are
in separate folders: use them as they are. Do not split them again, and do
not apply any cut to the test sample before the prediction.

1. After the prediction, evaluate the results in the fiducial region.
2. The fiducial region requires two b-jets with pT > 25 GeV and
   |eta| < 2.5, and two oppositely charged leptons that satisfy the same
   pT and eta requirements.
3. From the predicted results, extract the spin-correlation matrix C_ij
   and calculate the quantum-correlation observable
   delta = |C11 + C22| - C33 - 1.
   1. Event weight: 19.29e3 * 140 / N_raw, where N_raw is the number of
      raw events (before any cut).
   2. Unfold x_ij in the fiducial region to the truth x_ij in the full
      phase space.
   3. RooUnfold is available in <software>/RooUnfold, built with the ROOT
      installation in <software>/root/. Settings: RooUnfoldSVD, k = 5,
      Hunfold(2). After the unfolding, use the events with
      0 < truth ttbar mass < 400 GeV for the rest of the study.
   4. Plot the truth C_ij matrix, and the reconstructed C_ij matrix before
      and after the unfolding.
   5. Report the truth, reconstructed and unfolded values of delta, and
      the precision sigma(delta)/delta.
```

</details>

<details>
<summary>Search for a singly charged Higgs boson, H5± → W±Z (the signal samples are generated)</summary>

```text
Search for the singly charged Higgs boson H5± of the Georgi–Machacek (GM)
model, produced in vector-boson fusion (VBF) and decaying as
H5± → W±Z → ℓνℓℓ, at 13 TeV with 139 fb⁻¹. Use the selection of the ATLAS
GM VBF WZ analysis. Scan 22 mass points between 200 and 2000 GeV: every
25 GeV from 200 to 550 GeV, then 600, 700, 800, 900, 1000, 1500 and
2000 GeV.

The background samples already exist in <samples>/bkg_WZ and must not be
regenerated: WZ QCD, WZ EW, ZZ QCD, ZZ EW and VVV. They are indexed in the
samples.csv file there; do not use the superseded runs. Only the signal
has to be generated, with MadAgents. Generate it so that it can be
compared directly with these backgrounds: the same generator, shower and
detector settings, and the same lepton flavours (e, μ).

Then train one EveNet model per mass point and give the expected upper
limits on sinθ_H at 95% CL, computed with the CLs method, as a function of
the mass.
```

</details>

## How it works

```
   physics request     ┌──────────────────┐     HEP wiki (read-only):
   + input data    ──► │ physics-planner  │ ◄── knowledge, conventions, methods
                       └────────┬─────────┘
                                │ plan: head choice, slot mapping, targets, split mode,
                                │       training/output settings, observable definition
                       ┌────────▼─────────┐
                       │ present the plan │
                       │ wait for approval│ ◄── hard gate, not a formality
                       └────────┬─────────┘
                                │ approved
                       ┌────────▼─────────┐     reproducibility record: physics-planner is
                       │   save plan.md   │     an LLM, re-running it isn't guaranteed to
                       └────────┬─────────┘     reproduce the same plan
        ┌───────────────────────┘
        ▼
 data-converter  →  fine-tuner       →  predictor   →  data-reconverter  →  result-synthesizer
 (ROOT/.pt/h5 →     (train+predict,     (validates     (predictions →       (computes the
  npz/parquet)       one combined job)   prediction)    ROOT/.pt output)     observable)
                                                                                     │
                                                                           ┌─────────▼─────────┐
                                                                           │ physics-reviewer  │
                                                                           │ (blind recompute, │
                                                                           │ provenance, rerun)│
                                                                           └─────────┬─────────┘
                                                                                     ▼
                                                                        passed / failed / fabricated
```

When the samples have to be generated, the Monte Carlo generation comes first, because the full plan is written on real files:

```
 physics-planner: MC plan  ──►  approval  ──►  mc-generator (drives MadAgents)
   ──►  samples + samples.csv  ──►  physics-planner: full plan  ──►  approval  ──►  stages above
```

- **Approval.** No job runs before you approve the plan. All analysis questions are gathered into that plan. Afterwards Claude asks you only when a definition is missing or ambiguous, when a failure can't be recovered automatically, or when MadAgents raises a question the plan doesn't answer.
- **Review.** The result reaches you only after `physics-reviewer` has checked that the code implements the approved plan on this run's data. Its verdict is `passed`, `failed` or `fabricated` (a number that doesn't trace to executed code). A validation test that fails because of a method the plan itself states is reported as a caveat beside the number; nothing is repaired or rerun because of it.
- **Recovery.** A failed stage is repaired or rerun from its failure report, within fixed limits: three attempts per stage, five recovery cycles and two review rounds per run. If a planned value can't be executed (for example, the training doesn't fit the planned wall time), the smallest change that lets it run is made and recorded below the approved plan.

## The HEP wiki

The HEP wiki is the pipeline's knowledge base: physics knowledge, analysis conventions and method procedures such as unfolding. `physics-planner` consults it when planning and lists in the plan the pages that changed a decision. No agent writes to it. The wiki is required: if it is missing, Claude asks before planning whether to proceed without it.

At setup you choose the memory mode of the run. In `independent` mode (default) the planner does not read the wiki's records of earlier analyses, so a repeat of an analysis is an independent result. In `warm-start` mode it may read them.

## The eight subagents

| Agent | Role |
|---|---|
| `physics-planner` | Inspects the input data, consults the HEP wiki and writes the plan. Read-only. |
| `mc-generator` | Optional. Generates missing samples through MadAgents and validates them. |
| `data-converter` | Converts ROOT, `.pt` or `.h5` input into EveNet's format. |
| `fine-tuner` | Fine-tunes EveNet and runs the prediction, in one job. |
| `predictor` | Validates the prediction output. |
| `data-reconverter` | Writes the predictions to the output file (ROOT or `.pt`). |
| `result-synthesizer` | Computes the observable defined in the plan, with code that regenerates every reported number. |
| `physics-reviewer` | Reviews the result independently: blind recomputation, source of every number, rerun, conformance to the plan. |

Each agent is defined in `agents/<name>.md`.

## Supported heads

| Head | Priority |
|---|---|
| `TruthGeneration` | Primary — full support, including target/invisible-particle definition |
| `Assignment` | Primary — full support, including resonance decay-chain topology |
| `Classification` | Supported if you define real category labels; otherwise stays present-but-disabled |
| `ReconGeneration`, `GlobalGeneration` | Supported, but low priority — only propose these when the goal specifically calls for them |
| `Segmentation`, `Regression` | **Not yet supported** — `physics-planner` will flag rather than guess if an analysis seems to need one |

`physics-planner` can select more than one head per analysis (e.g. `TruthGeneration` + `Assignment` to predict an invisible particle within a specific reconstructed resonance).

## Input and output formats

ROOT (`.root` ntuples), `.pt` (PyTorch tensor files) and HDF5 (`.h5`) are supported as input. The output format follows the input:

| Input | Output |
|---|---|
| ROOT | ROOT |
| `.pt` | `.pt` |
| `.h5` | `.pt` (h5 is never written back) |

For `.pt` output, the `data-reconverter` stage can be skipped; `result-synthesizer` then reads the validated prediction file directly, and the final report says so.

## What's in this repo

```
CLAUDE.md                          Orchestration logic — auto-loaded every session
agents/
  physics-planner.md               Plans; read-only; its plan gathers every question for you
  mc-generator.md                  MC production through a headless MadAgents session (optional)
  data-converter.md                ROOT/.pt/h5 -> npz/parquet
  fine-tuner.md                    Fine-tuning + prediction (combined Slurm/Docker job)
  predictor.md                     Validates prediction output
  data-reconverter.md              Predictions -> ROOT/.pt output
  result-synthesizer.md            Computes the physics observable
  physics-reviewer.md              Independent review of the result (provenance, reproduction, plan conformance)
agent-resources/
  setup/setup.md                   One-time setup (EveNet-Full, container, W&B, weights, HEP wiki)
  shared/workflow-state.md         Run state, report schemas, repair-mode contract
  mc-generator/                    MadAgents relay + wait scripts, request template, samples.csv schema
  data-converter/                  event_info template, data-prep scripts, slot packing, examples
  fine-tuner/                      finetune/predict templates, job-submission scripts
                                   (predictor uses the same predict template)
  data-reconverter/                export scripts
LICENSE                            MIT License
```

## Things worth knowing

- **Run directory.** Everything a run produces lives under `<evenet_full>/run/<project_name>/`, including the approved plan (`plan.md`).
- **Checkpoints.** Fine-tuning starts from `checkpoints.20M.a4.last.ckpt` (EveNet-Full), and the prediction uses `<run_dir>/ckpts/last.ckpt`, unless you ask for another one in the plan.
- **Reproducibility.** With the same plan, repeated runs give results that are consistent within the fluctuations caused by changing the random seed of the training. The data split uses a fixed seed.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- Git (to clone `EveNet-Full`, the HEP wiki and this repo)
- NERSC account with Shifter, or a Docker host with GPU access
- A [Weights & Biases](https://wandb.ai/) account and API key
- For Monte Carlo generation only: a [MadAgents](https://github.com/MadGraphTeam/MadAgents) folder install with MadGraph available to it, and Slurm for the generation jobs

## Citation

If you use EveAgent in your research, please cite our paper:

```bibtex
@article{Huang:2026cnn,
    author = "Huang, Owen and others",
    title = "{Agentic AI for Automated Foundation Model Analysis in HEP}",
    eprint = "2612.19233",
    archivePrefix = "arXiv",
    primaryClass = "hep-ex",
    month = "12",
    year = "2026"
}
```

EveAgent builds on EveNet. Please also cite:

```bibtex
@article{Hsu:2026sww,
    author = "Hsu, Ting-Hsiang and others",
    title = "{EveNet: A Foundation Model for Particle Collision Data Analysis}",
    eprint = "2601.17126",
    archivePrefix = "arXiv",
    primaryClass = "hep-ex",
    doi = "10.1038/s42256-026-01322-9",
    month = "1",
    year = "2026"
}
```
