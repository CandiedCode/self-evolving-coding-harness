# Study plan: building a first self-evolving harness

Source: intro call, Dec 18 2026. This is for someone who hasn't built a self-evolving harness before.

> Reading list: **[papers/](papers/README.md)** has the top 10 papers of 2026 on self-evolving harnesses, with summaries.

> New to this? Start with **[overview.md](overview.md)**, which shows with diagrams how Cordis, APM, the optimizers and the eval loop fit together.

## 1. The task in one paragraph
The professor will send a **2-pager on building a first self-evolving harness**, a **tutorial on Cordis + APM** (+ MCP), and a **model key** with a limited number of runs. Using their framework, build a **self-evolving coding agent**: a harness that does a Git-style workflow (issue → branch → patch → tests → review → PR) and **rewrites its own code, prompts and skills from traces and feedback so it measurably improves**. They'll run their own **assessment** to check that it improved and didn't drift the wrong way, and they want you to explain *what* evolved, *how* and *why*. It's a speed-of-learning test: a first harness should take hours to a day or two. **Soft target: early January. Hard limit: ~Jan 15, 2027.** Bonus points for applying it to a **unique use case of your own**. Submit by **detailed email** with a **public repo**.

### About the professor's research
Sriram Vishwanath (Georgia Tech ECE, previously UT Austin) has published on evolving harnesses himself. See [papers/README.md](papers/README.md#the-professors-own-work-read-first):
- **AIProver** evolves a harness's whole control flow, driven by verifier **diagnostic certificates**.
- **From Verification Failures to Reusable Guidance for Coding Agents** turns failure diagnoses into reusable guidance.

Takeaway: make your **verifier explain failures** (not just pass/fail), gate on fresh held-out tasks, and be ready to justify why your evaluation is trustworthy.

## 2. Core concepts to understand first
- **Agent = base model + harness.** The model is a commodity. The harness (prompting, tools, control flow, memory, permissions, verification) is the skill.
- **Static vs dynamic vs self-evolving**
  - *Static*: fixed rules.
  - *Dynamic*: makes runtime decisions (triage/routing), but its code is fixed.
  - *Self-evolving*: **the harness's code itself changes over time**, regenerated from feedback + traces, and gets better with each regeneration.
- **Inside a harness** (as described in the intro call):
  - task + context input
  - **policy & routing** layer
  - **verification** of results
  - **trace capture** (logging what actually happened)
  - integrations (APIs, **MCP**, endpoints)
  - **permissions & sandboxing**
- **The evolution loop**:
  - Traces show what happened.
  - A **verifier/feedback signal** says whether it was good. For coding: tests, CI, review.
  - A **reflector/evolver** proposes changes.
  - **Gating** on held-out tasks accepts or rejects them.
  - **Versioning** lets you roll back.
- **Main risk: "self-evolving in the wrong direction."** If the rewrite is garbage, the harness degrades. A real eval set, holdout gating and rollback are not optional.
- **Builder vs framework-understander vs architect.** Use the framework first, then be able to tear it apart and explain which module helped and why.

## 3. The stack map (as named in the intro call)
| Layer | Tool | Notes |
|---|---|---|
| Kernel / plugin runtime | **Cordis** ("Cordus") | [Cordis.md](Cordis.md) |
| Versioning of evolvable artifacts | **APM**, Agent Package Manager (Microsoft) | [APM.md](APM.md) |
| Prompt management | **GEPA** | [GEPA.md](GEPA.md) |
| Workflow optimization | **AFlow** | [AFlow.md](AFlow.md) |
| Skill evolution | **A-Evolve** | [A-Evolve.md](A-Evolve.md) |
| Context memory + token management | **MemRL** ("MBRL") | [MemRL.md](MemRL.md) |
| Tools / integrations | **MCP** | [MCP.md](MCP.md) |
| Base models | GLM 5.3, DeepSeek V4.1 Flash, local | [models.md](models.md) |
| Prior-art harnesses | Pi, Hermes Agent, Cline | [reference-harnesses.md](reference-harnesses.md) |

```
        ┌──────────────────────────────────────────────────────────────┐
        │                     Cordis runtime (plugins)                 │
 task ─>│ policy/route ─> workflow (AFlow) ─> prompts (GEPA)           │─> result
        │      memory/context (MemRL)   skills (A-Evolve)   tools(MCP) │
        └───────────────┬──────────────────────────────────────────────┘
                        │ traces
                        v
               verify (tests/CI/review) ──> score
                        │
                        v
               reflect / evolve (edit skills, prompts, workflow code)
                        │
                        v
               gate on holdout ──fail──> rollback
                        │pass
                        v
               version (git tag + APM) ──> hot-reload plugin (Cordis) ──> next run
```

## 4. Study order
### Phase 0: Day 1: orient (≈ half a day)
- [ ] Review the intro-call notes on harness components and the framework stack (sections 2–3 below)
- [ ] Read [reference-harnesses.md](reference-harnesses.md): static vs self-evolving, Pi's 4-tool loop
- [ ] Read [MCP.md](MCP.md) and build the tiny `run_tests` server
- [ ] Set up model access ([models.md](models.md)): a local model via Ollama + one OpenAI-compatible client wrapper. Keep the professor's key for evals.
- [ ] Skim the A-Evolve README: its Solve → Observe → Evolve → Gate → Reload loop is the clearest public template

### Phase 1: a minimal (non-evolving) coding harness (≈ 1 day)
- [ ] Agent loop with tools: read / write / edit / bash (Pi-style), plus `git` and `pytest`
- [ ] Git workflow: take an issue → branch → patch → run tests → self-review → PR/merge
- [ ] **Trace capture** from day one: every step, prompt, tool call, output, tokens, cost → JSONL
- [ ] Sandboxing: run in a throwaway worktree/container, allowlist commands
- [ ] Build an **eval set**: 10–30 small bugs with failing tests (from your own repos or SWE-bench-Lite-style tasks), split into **train / holdout**

### Phase 2: make it self-evolve (≈ 1–2 days)
- [ ] Verifier: tests-pass rate, plus diff size/lint, plus optional LLM review score
- [ ] Reflector: an LLM reads failing traces and proposes **one** change to a skill, prompt or workflow step
- [ ] Gate: re-run the holdout. Accept only if it doesn't regress, otherwise revert.
- [ ] Version every accepted change (git tag `evo-N`)
- [ ] Run 5–10 cycles and **plot score vs version**. Record what changed each time and why it helped.

### Phase 3: framework deep-dive (when the tutorial arrives)
- [ ] **Cordis**: plugins, `inject`, fibers, `ctx.effect` disposers, events, HMR. Why reversible effects make self-modification safe. ([Cordis.md](Cordis.md))
- [ ] **APM**: `apm.yml`, lockfile, `.apm/` sources vs deployed files, tags as releases ([APM.md](APM.md))
- [ ] Port your Phase 1–2 harness onto their framework, or use theirs from the start if the 2-pager says so
- [ ] Then the optimizers, one at a time: A-Evolve (skills) → AFlow (workflow) → GEPA (prompts) → MemRL (memory)
- [ ] Take one module out (ablate it) and measure the effect. This is the "tear it apart" insight they want.

### Phase 4: differentiate and submit
- [ ] Pick a **unique use case** (ideas: a domain-specific coding agent for your own stack, CUDA/kernel tuning, docs-to-tests, infra/IaC review)
- [ ] Write up: what you built, eval method, score curve, what evolved and why, failure modes ("evolved wrong" examples), what you'd change in the framework
- [ ] Email the professor with the repo link

## 5. Eval / verification ideas for a coding harness
- **Primary metric:** % of holdout tasks where hidden tests pass after the agent's patch
- **Secondary:** steps/tokens/cost per solved task, patch size, lint/type errors, unnecessary file changes
- **Datasets:** your own repos with seeded bugs; SWE-bench Lite / Verified subsets (https://www.swebench.com); HumanEval / MBPP for quick sanity checks
- **Guards against "wrong-direction" evolution:** a fixed holdout set never used by the reflector, multiple runs per task (variance), regression gate, keep the full version history
- **Report:** a table of version vs score vs change summary

## 6. Deliverable checklist
- [ ] Public GitHub repo (README with setup + how to run evolution + how to run eval)
- [ ] Seed harness version and evolved versions (tags) with diffs
- [ ] Traces and eval results committed (or a sample)
- [ ] Score-over-versions chart
- [ ] Explanation: *what* evolved, *how* the mechanism works, *why* it improved
- [ ] Optional: unique use-case demo
- [ ] Detailed email to the professor

## 7. Questions to ask the professor
- [ ] **"MBRL" for memory: is that MemRL (arXiv 2601.03192)?** What does "token management" cover?
- [ ] Is "Cordus" = Cordis (cordiverse/cordis), and is the package based on DeepSeek Harness?
- [ ] What modifications ("Band-Aids") have you made to APM?
- [ ] What's the assessment mechanism: your own task set? Which model do you run it on?
- [ ] Model key: which model, how many runs, what happens at the limit?
- [ ] Is TypeScript (Cordis) required for harness code, or can evolvable parts be in Python?

## Glossary
- **Harness**: all the code around a model that makes it an agent
- **Trace**: a step-by-step record of an agent run
- **Verifier**: produces the feedback signal (tests, CI, reviewer)
- **Gate**: an accept/reject check on held-out tasks before keeping a change
- **Skill**: a reusable instruction/procedure file (`SKILL.md`) the agent loads on demand
- **Hot swap**: replace a plugin at runtime without restarting (Cordis HMR)
- **Micro-kernel**: a small core where every capability is a plugin
