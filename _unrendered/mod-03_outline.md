# Analysis and Verification of Results (Module 3): Outline

_First pass after the 2026-11-10 Module 3 meeting (2026-11-11), for team review. This is now the working outline. The earlier planning document, `mod-03_comparison-and-outline.md` (and its commented Google Doc), is kept as background for the comparison with related trainings, the design rationale, block-level time estimates and sources._

_Items marked † change often; re-verify them before each delivery._

**Scope.** Learners work through one **shared ecological case study** (dataset to be chosen when the lesson content is developed) and then apply the same workflow to their own projects. The module teaches how to use AI to **draft analysis code, compare candidate methods, and suggest and run checks**. It does not cover choosing research methods, field work or data collection, or open-ended "let the AI analyse my data" exploration. R in Positron is the focus.

**Structure.** One module (former 3a and 3b merged), in four stages: **setup → chat → IDE → CLI**, with verification as a procedure used throughout. The module is self-contained: every activity has its own materials, and outside resources appear only as further reading.

## Learning objectives

1. *Write* a task brief, grounded in an analysis plan, that gets AI to draft reproducible analysis code (not results).
2. *Choose* between chat, IDE and command-line (CLI) agent interfaces for a task, based on what each can see and do with your code and data.
3. *Verify* AI-drafted analyses with truth checks, statistical and non-statistical validation, and checks written into the code.
4. *Configure* a CLI agent with AGENTS.md, skills, permissions and harness hooks, and *supervise* a multi-step analysis with it.
5. *Limit* what you share with AI tools, and *document* AI-assisted work so it can be reproduced.

## Before the workshop: setup page and tech check

- **Prerequisites:**
  - Git basics: init, commit, diff, revert, push and pull;
  - a GitHub account.
- **Install locally:** Positron, Posit Assistant and OpenCode.
- **Model access** (pick the first that applies)†:
  1. an institutional resource (enterprise AI, campus gateway);
  2. GitHub Education / Copilot;
  3. a low-cost paid tier of Claude or ChatGPT (an acceptable, small expense);
  4. **free option:** OpenCode's free models.
- **Tech check:** a separate session before the workshop. Each learner confirms a test call to the model from Posit Assistant and from OpenCode.

## 1. Chat

- **Quick contrast (short):** with public toy data, ask a web chat to analyse and plot the data. Then ask: can you rerun this, inspect it, or put it under version control? This motivates the rest of the module: *code you run yourself, not results computed in a chat.*
- **Plan before prompting:** state the question, data and intended analysis in two or three sentences. The AI implements and checks the plan; it doesn't choose the research design.
- **Cold-read test first:** give a vague request to a fresh session and see what it assumes.
- **The task brief:** goal, context (data card, key columns), limits, inputs, output, an example and "done when". Use a worked brief from the case study. Instruct the model to *ask clarifying questions rather than assume*.
- **Analysis requests in three steps:** decide the method (your call), plan the implementation, then write the code one step at a time.
- **Data card:** introduced here as input to the brief. It's also in Module 1, cross-referenced.
- **What does the chat see?** Only what you paste. Paste the schema and toy rows, never sensitive data or keys.

## 2. IDE: Positron + Posit Assistant

- What the assistant can see: open files, the project, R session objects. Close sensitive files; keep secrets in `.Renviron`.
- Inline completion vs. the assistant panel. Read every suggestion and every diff before accepting.
- Revise a case-study script in small steps: plan 3–5 fixes, apply one at a time, commit after each, and re-run the checks.

## 3. Verify before you trust (used in the IDE and CLI stages)

- **Why bother:** in controlled tests on ecological analyses, even strong models rarely produce a fully correct analysis, sometimes switch methods without saying so, and sometimes report success on steps that failed (Brown 2026).
- *Activity:* in groups, discuss and propose verification strategies before the checks are introduced.
- **First step in verification:**
  - frame expectations before running (direction, magnitude, sample sizes);
  - truth checks: predict, then run on a toy table; recover known effects from a **pre-built simulated dataset**; compare with independent values;
  - *Activity:* find a **planted, plausible bug** (e.g. NA vs. zero counts, grouping at the wrong level).
- **Statistical validation:**
  - subgroup and sensitivity checks;
  - non-statistical checks: data integrity, visual checks, domain plausibility;
  - *Activity:* critique the chosen method (distribution family, random effects, autocorrelation, diagnostics).
- **Checks in code:**
  - write expected values down as assertions that stop the script (base R `stopifnot()`; data-validation packages optional);
  - checks that need no known answer: shuffle the rows, permute the response, fit the same model with two packages, add a decoy group.
- **Using AI to check AI:**
  - a fresh session or a different model reviews the code (a clean review is not proof);
  - confirm that suggested packages exist (slopsquatting);
  - when debugging, share a minimal reproducible example with the AI and ask for an explanation, not just a fix.

## 4. CLI agent: OpenCode (and Posit Assistant's agent mode where available†)

- **Safe setup before power:** sort the case study's agent actions into tiers (allow / ask first / only I do this / never) and set permissions to match. Commit before the agent's first task.
- **AGENTS.md:** project purpose, how to run and test, conventions (`data/raw` is read-only), guardrails, including **"never push unless asked"**. Point it to a separate analysis-plan file. One AGENTS.md works across models and vendors in OpenCode.
- **Skills:** write an `eco-data-qc` skill (a QC checklist plus a small R script with run and test steps).
- **Agent-harness hooks** (not Git hooks): enforced checks that block writes to `data/raw/` and block `git push`. Instructions in AGENTS.md are requests; hooks are enforced.
- **Supervised run:** plan mode first, with human review (a stronger model plans, a cheaper model implements). The agent builds ingest → clean → QC → analyse → figure → report, with a human checkpoint and a commit at each stage. Check "done" claims and silent method substitutions against the plan.
- **Provenance:** log the model, version, provider, harness and date. Commit AGENTS.md and skills with the code, without secrets. Hand-off to Module 4 for disclosure.
- *Optional:* re-run one stage with a different model and compare.

## Wrap-up

- A one-page AI-assisted analysis checklist.
- A take-home plan for applying the workflow to your own project, including which access option you'll use and which data it's approved for.
- Reflection: "What did the AI get wrong, and how did you catch it?"

## Optional instructor demos (not core)

- Claude Code or other harnesses, at the instructor's discretion.
- Vendor desktop apps (e.g. Claude Cowork, the Codex app) and cloud agents: mention that they exist; no activities.

## Optional extensions

- **E1** LLMs as part of the method: validate a model used as a measurement instrument.
- **E2** Evaluate models on your own task.
- **E4** (advanced) More hooks, and a shareable lab configuration.
- **E5** Build a minimal agent by hand (team to review first).
- **E6** Critically evaluate claims about AI coding (`mod-03_exercise-critical-evaluation.md`).
- **MCP** servers and connectors (moved out of the core).

## Candidates for callout boxes or separate modules

Relevant tools and technologies outside the core curriculum:
- version control and Git basics (prerequisite; possible separate module);
- dev containers and GitHub Codespaces;
- `renv` / `uv` lockfiles and session info;
- local models (Ollama, LM Studio);
- MCP setup;
- `testthat` and formal testing;
- HPC and open-weight model serving (former E3; out of scope).

## Note: cloud and national resources

We are leaning away from these but have not ruled them out:
- **CyVerse:** free through the ESIIL tool, for ESIIL learners only. Account provisioning depends on one person.
- **NSF ACCESS / Jetstream2 Inference Service:** free open-weight models for US researchers†.
- **GitHub Codespaces:** about 60 h/month free†, but subject to pricing changes.
- **UCSB Code Workspace:** pending Li's follow-up; it may inform the environment decision (currently local Positron).

## Shared with Module 1 (cross-referenced)

Covered in both modules, with the material strengthened in whichever module it fits best: free ≠ private (data-use settings); cost literacy (subscriptions vs. pay-per-token, spending caps, smaller models); what each interface sees; the model and interface comparison activity; the data card.

## Open items

- Choose the case-study dataset (shared across modules; a static extract from DataONE rather than an API package).
- Li: UCSB Code Workspace follow-up.
- Confirm whether free models work in Posit Assistant†. If not, OpenCode is the free path.
- Agree the cross-referencing plan with the Module 1 team.
- Sarah's idea of a dated, crowd-sourced list of working OpenAI-compatible endpoints (workshop-level).
- Next meeting: 1 December 2026.
