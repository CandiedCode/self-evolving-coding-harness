# Papers: self-evolving agent harnesses (2026)

Twenty-two 2026 papers (plus two by the professor) on agents that improve their own **harness**: the prompts, tools, skills, memory and control flow around a frozen model. PDFs are in this folder. Back to [plan.md](../plan.md) · [overview.md](../overview.md).

**How these were picked** (Dec 18, 2026):
- Searched the arXiv API ("self-evolving" + agent, "agent harness", "harness engineering", skill evolution, self-improving coding agents). That gave ~230 papers from 2026.
- Searched the web for which papers other 2026 papers cite most.
- Ranked candidates by **OpenAlex citation counts**. Semantic Scholar refused requests without an API key.
- **#1–10**: the most cited, plus two recent coding-specific papers (#9, #10) that match the assignment.
- **#11–20** (added later): chosen for **relevance, not citations**. Many are only weeks old. They fill four gaps: the professor's own stack (Cordis, A-Evolve, micro-kernel harnesses), diagnosing harnesses before evolving them, stopping evolution from fooling itself, and coding-agent specifics.
- Citation counts are a snapshot and move quickly.

## The professor's own work (read first)
Sriram Vishwanath (Georgia Tech ECE, previously UT Austin) has two 2026 papers directly on this topic. Both make **verifiers and diagnostics the driver of improvement**, which is a strong hint about what he'll look for in your submission. His other recent agent-adjacent work: [VeryTrace](https://arxiv.org/abs/2606.24124) (verifying reasoning traces), [program output/state prediction](https://arxiv.org/abs/2610.11889), [prompt-injection probes](https://arxiv.org/abs/2610.18408), [the verbose context problem](https://arxiv.org/abs/2606.29503).

| # | Paper | arXiv | Date | Cites* | PDF |
|---|---|---|---|---|---|
| P1 | AIProver: Agentic Auto-Formalization via Certificate-Driven Evolving Harness | [2610.05367](https://arxiv.org/abs/2610.05367) | Oct 2026 | — | [pdf](prof-01-aiprover-evolving-harness-2610.05367.pdf) |
| P2 | From Verification Failures to Reusable Guidance for Coding Agents | [2609.39022](https://arxiv.org/abs/2609.39022) | Sep 2026 | — | [pdf](prof-02-verification-failures-to-guidance-2609.39022.pdf) |

### P1. AIProver: Agentic Auto-Formalization of Mathematical Research via Certificate-Driven Evolving Harness
Jana, Hoang, Luna, …, Vishwanath, Ganesh · https://arxiv.org/abs/2610.05367

**Summary:** Translates research-level math proofs into Lean. It fine-tunes a 119B open-weight model **and** evolves its tool-calling harness with **HarnessEvolve**, an evolutionary search over the **whole harness control flow**. Verifiers check type correctness, proof completeness and semantic correctness, and return **rewards plus diagnostic certificates**. These drive both model fine-tuning and harness evolution, alternately, so the harness is re-tailored to each updated model. It introduces LoCoBench (58.9k instances). Pass@4 semantic correctness goes from 15.7% to 36.7%, beating other open-weight systems. Packaged **as a Claude Code / Codex skill**, it lifts them from 41.9% to 79.8% and from 34.1% to 62.4%, at 24% lower cost than a leading alternative.

**Why it matters here:** This is the professor's own evolving harness. Note the pattern:
- The evolution signal is a **structured certificate** explaining *why* something failed, not a pass/fail bit.
- The whole control flow is the search space.
- Harness and model co-evolve (like #10 Self-HPO).
- The result ships as a **skill**, the same unit APM manages.

### P2. From Verification Failures to Reusable Guidance for Coding Agents
Zhai, Chen, Zhang, Vishwanath, Rosu · https://arxiv.org/abs/2609.39022

**Summary:** Coding agents must show a program meets its spec *and* that the spec captures what was asked. The paper turns **expert diagnosis of verification failures into reusable guidance**: executable language semantics (K framework) plus a kit of procedures for building specs, repairing proofs and **auditing spec adequacy**. It reaches 164/164 on HumanEval after targeted repairs. Audits catch every defect in deliberately flawed packages that still **passed their proofs**. Results with "complete acceptance rules" vs generic advice are mixed, which motivates better guidance selection.

**Why it matters here:** "Failures become reusable guidance" is skill evolution for coding agents. Also note the warning: **passing the checks is not the same as being correct**, so audit your verifier. Expect him to probe how you know your evaluation is right.

## Reading order for the assignment
0. **P1 and P2**: the professor's own papers (see above).
1. **#9 Survey**: map of the field (what evolves, when, from what signal).
2. **#1 Meta-Harness**: the core idea of searching over harness code, using traces.
3. **#4 Self-Harness** and **#2 AHE**: concrete loops for coding agents you can copy.
4. **#6 RRSI** and **#8 RHO**: how to avoid overfitting, and what to do without labels.
5. The rest as needed: **#3 MemRL** (memory), **#7 Adaptive Auto-Harness** (A-Evolve, long-running), **#5 HarnessX** (composable framework), **#10 Self-HPO** (harness + RL).
6. **Before you build:** **#14 Harness Engineering anatomy** (what's inside real harnesses) and **#11 Cordis** (the kernel you'll be given).
7. **When designing your gate:** **#17 Self-Regression-Test**, **#18 memory failure modes**, **#16 ModularRSI**.
8. **For the write-up:** **#15 Model or Harness?** (classify the failures your evolution fixed) and **#19 forgetting** (test whether gains survive).
9. **Going further:** **#21** (theory: when evolution provably generalizes) and **#22 HSI** (evolving the evolver).

## Summary table

| # | Paper | arXiv | Date | Cites* | PDF |
|---|---|---|---|---|---|
| 1 | Meta-Harness: End-to-End Optimization of Model Harnesses | [2603.28052](https://arxiv.org/abs/2603.28052) | Mar 2026 | 539 | [pdf](01-meta-harness-2603.28052.pdf) |
| 2 | Agentic Harness Engineering (AHE) | [2604.25850](https://arxiv.org/abs/2604.25850) | Apr 2026 | 242 | [pdf](02-agentic-harness-engineering-2604.25850.pdf) |
| 3 | MemRL: Runtime RL on Episodic Memory | [2601.03192](https://arxiv.org/abs/2601.03192) | Jan 2026 | 192 | [pdf](03-memrl-2601.03192.pdf) |
| 4 | Self-Harness: Harnesses That Improve Themselves | [2606.09498](https://arxiv.org/abs/2606.09498) | Jun 2026 | 188 | [pdf](04-self-harness-2606.09498.pdf) |
| 5 | HarnessX: Composable, Adaptive, Evolvable Harness Foundry | [2606.14249](https://arxiv.org/abs/2606.14249) | Jun 2026 | 86 | [pdf](05-harnessx-2606.14249.pdf) |
| 6 | RRSI: Regularized Recursive Self-Improvement of Harnesses | [2609.24972](https://arxiv.org/abs/2609.24972) | Sep 2026 | 80 | [pdf](06-rrsi-2609.24972.pdf) |
| 7 | Adaptive Auto-Harness | [2606.01770](https://arxiv.org/abs/2606.01770) | Jun 2026 | 50 | [pdf](07-adaptive-auto-harness-2606.01770.pdf) |
| 8 | Evolving Agents in the Dark (RHO) | [2606.05922](https://arxiv.org/abs/2606.05922) | Jun 2026 | 49 | [pdf](08-rho-evolving-agents-in-the-dark-2606.05922.pdf) |
| 9 | Self-Evolving Coding Agents (survey) | [2608.03392](https://arxiv.org/abs/2608.03392) | Aug 2026 | 11 | [pdf](09-self-evolving-coding-agents-survey-2608.03392.pdf) |
| 10 | Self-Evolving Coding Agents via Harness-Policy Optimization (Self-HPO) | [2610.22791](https://arxiv.org/abs/2610.22791) | Oct 2026 | 7 | [pdf](10-self-hpo-harness-policy-optimization-2610.22791.pdf) |
| | ***The professor's stack*** | | | | |
| 11 | A Programming Paradigm for Spatiotemporal Composability (Cordis) | [2608.25512](https://arxiv.org/abs/2608.25512) | Aug 2026 | 24 | [pdf](11-cordis-spatiotemporal-composability-2608.25512.pdf) |
| 12 | Position: Agentic Evolution is the Path to Evolving LLMs (A-Evolve) | [2602.00359](https://arxiv.org/abs/2602.00359) | Jan 2026 | 27 | [pdf](12-agentic-evolution-position-2602.00359.pdf) |
| 13 | vHarness: Formally Verifying Agent Harnesses via a Microkernel Architecture | [2612.20556](https://arxiv.org/abs/2612.20556) | Dec 2026 | 0 | [pdf](13-vharness-microkernel-2612.20556.pdf) |
| | ***Understanding harnesses*** | | | | |
| 14 | Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents | [2609.00006](https://arxiv.org/abs/2609.00006) | Jul 2026 | 28 | [pdf](14-harness-engineering-anatomy-2609.00006.pdf) |
| 15 | Model or Harness? Taxonomy for Localizing Agent Failures | [2607.28802](https://arxiv.org/abs/2607.28802) | Jul 2026 | 20 | [pdf](15-model-or-harness-failure-taxonomy-2607.28802.pdf) |
| | ***Keeping evolution honest*** | | | | |
| 16 | ModularRSI: Modular and Generalizable Recursive Harness Self-Improvement | [2609.14857](https://arxiv.org/abs/2609.14857) | Sep 2026 | 38 | [pdf](16-modularrsi-2609.14857.pdf) |
| 17 | Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents | [2611.36802](https://arxiv.org/abs/2611.36802) | Nov 2026 | 0 | [pdf](17-self-regression-test-2611.36802.pdf) |
| 18 | Where Self-Evolving Memory Systems Lose Their Gains | [2611.39847](https://arxiv.org/abs/2611.39847) | Nov 2026 | 0 | [pdf](18-self-evolving-memory-failure-modes-2611.39847.pdf) |
| | ***Coding-agent specifics*** | | | | |
| 19 | Can Coding Agents Sustain Continual Evolution without Forgetting? | [2611.03219](https://arxiv.org/abs/2611.03219) | Nov 2026 | 4 | [pdf](19-coding-agents-continual-evolution-forgetting-2611.03219.pdf) |
| 20 | Skill Dreaming: Evolving Repository Skills through Pull Request Streams | [2610.36188](https://arxiv.org/abs/2610.36188) | Oct 2026 | 0 | [pdf](20-skill-dreaming-pr-streams-2610.36188.pdf) |
| | ***Theory and hierarchy*** | | | | |
| 21 | Self-Evolving Agent Harness (formal framework + theory) | [2610.18813](https://arxiv.org/abs/2610.18813) | Oct 2026 | 7 | [pdf](21-self-evolving-agent-harness-theory-2610.18813.pdf) |
| 22 | Hierarchical Self-Improvement (HSI): Task-Specific Evolvable Agent Harnesses | [2608.08466](https://arxiv.org/abs/2608.08466) | Aug 2026 | — | [pdf](22-hierarchical-self-improvement-hsi-2608.08466.pdf) |

\*OpenAlex `cited_by_count` on 2026-12-18.

---

## 1. Meta-Harness: End-to-End Optimization of Model Harnesses
Lee, Nair, Zhang, Lee, Khattab, Finn (Stanford / DSPy authors) · https://arxiv.org/abs/2603.28052

**Summary:** Treats the harness (the code deciding what to store, retrieve and show the model) as the thing to optimize. An outer loop uses an **agentic proposer that can read the source code, scores and full execution traces of every previous candidate through a filesystem**, instead of compressed feedback like most text optimizers. It beats a state-of-the-art context-management system by 7.7 points with 4× fewer tokens, improves IMO-level math retrieval by 4.7 points across five held-out models, and finds coding harnesses that beat hand-engineered ones on TerminalBench-2.

**Why it matters here:** The most-cited paper of the year on this topic, and the clearest statement of "the harness is code, so search over code". Key lesson: **give the proposer raw traces, not summaries**. A-Evolve later added Meta-Harness as a built-in algorithm.

## 2. Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses
Lin, Liu, Pan, et al. · https://arxiv.org/abs/2604.25850

**Summary:** A closed loop built on three kinds of observability:
- **Component**: every editable harness part is a file, so edits are explicit and **revertible**.
- **Experience**: millions of trajectory tokens are distilled into a layered evidence corpus the evolver can actually read.
- **Decision**: every edit comes with a **predicted effect**, checked against the next round's results.

Ten iterations take Terminal-Bench 2 from 69.7% to 77.0%, beating Codex-CLI's human-designed harness. The evolved harness transfers to SWE-bench-verified and to other model families. Ablations show the gains come from **tools, middleware and memory, not the system prompt**.

**Why it matters here:** Very close to the assignment. "Each component is a revertible file" mirrors Cordis plugins plus APM. "Every edit is a falsifiable prediction" is a great pattern for the write-up the professor wants.

## 3. MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory
Zhang, Wang, Zhou, et al. (SJTU / MemTensor) · https://arxiv.org/abs/2601.03192 · code: https://github.com/MemTensor/MemRL

**Summary:** Keeps the model frozen and makes **episodic memory** the thing that learns. Each memory stores an intent, an experience and a learned utility Q. **Two-phase retrieval** recalls by similarity, then re-ranks by Q. Q is updated from environment reward, so the agent learns which past experiences actually help. It outperforms RAG- and memory-based baselines on HLE, BigCodeBench, ALFWorld and Lifelong Agent Bench, with no weight updates.

**Why it matters here:** This is the "MBRL" (context memory management) piece of the professor's stack. See [MemRL.md](../MemRL.md).

## 4. Self-Harness: Harnesses That Improve Themselves
Zhang, Zhang, Li, et al. · https://arxiv.org/abs/2606.09498

**Summary:** The agent improves **its own** harness, with no human engineer and no stronger external model. The loop has three stages:
1. **Weakness Mining**: find model-specific failure patterns in traces.
2. **Harness Proposal**: diverse but *minimal* edits tied to those failures.
3. **Proposal Validation**: accept only after **regression testing**.

Starting from a minimal harness, it was tested on Terminal-Bench-2.0, SWE-bench Verified and AppWorld with three base models, **including GLM-5**. All nine model–benchmark combinations improved on both held-in and held-out tasks, with up to 132% relative gain.

**Why it matters here:** Almost exactly the assignment's loop, run on the same model family the professor will likely give you (GLM). Good template for the reflect → gate → keep cycle.

## 5. HarnessX: A Composable, Adaptive, and Evolvable Agent Harness Foundry
Chen, Lu, Zhao, et al. · https://arxiv.org/abs/2606.14249 · https://darwin-agent.github.io/HarnessX/

**Summary:** Builds harnesses from **typed primitives** combined through a "substitution algebra". It evolves them with **AEGIS**, a trace-driven multi-agent evolution engine framed as a mirror of reinforcement learning, and feeds trajectories back into both harness updates and model training. Average gain +14.5% (up to +44%) across ALFWorld, GAIA, WebShop, τ³-Bench and SWE-bench Verified, with the biggest gains where baselines are weakest.

**Why it matters here:** The "composable primitives you can swap" idea is the same design philosophy as Cordis plugins. Useful for thinking about how to structure evolvable units.

## 6. RRSI: Regularized Recursive Self-Improvement of Agent Harnesses
Xia, Han, Wang, et al. (Google Research, with Meta-Harness's first author) · https://arxiv.org/abs/2609.24972 · code: https://github.com/google-research/rrsi

**Summary:** Shows that harness self-improvement **overfits**: big in-distribution gains that shrink or vanish out of distribution. It adds regularization:
- The proposer has an **annealed edit budget** (fewer bundled edits over time) and explores untried trajectories.
- The selector has a **critic** that rejects benchmark-specific edits and a **pruner** that drops edits that are too small, too costly or no longer useful.

Up to +6.0 points in-distribution and +4.3 on five out-of-distribution benchmarks, with 30% fewer tokens.

**Why it matters here:** This is the "self-evolving in the wrong direction" warning from the call, with a fix. Use its ideas in the gate: limit edits per cycle, penalize benchmark-specific hacks.

## 7. Adaptive Auto-Harness: Sustained Self-Improvement for Agentic System Deployment on Open-Ended Task Streams
Liu, Shi, Sang, et al. (A-EVO-Lab) · https://arxiv.org/abs/2606.01770 · code: https://github.com/A-EVO-Lab/a-evolve

**Summary:** For long-running deployments on changing task streams, it separates a **persistent evolution workspace** from the **deployable harness** and makes the evolution procedure interchangeable. It compares five prior approaches on prediction markets, security challenges and forecasting. With the same Sonnet solver, evolution lifts market accuracy from 22.2% to 80.9% and security Pass@1 from 37.2% to 50.2%. Finding: **accumulating artifacts doesn't guarantee lasting gains**, and knowledge can lose value as tasks shift, so continued revision matters.

**Why it matters here:** From the A-Evolve team, and it ships in the A-Evolve repo. The workspace/deployable split matches APM's source vs deployed files. See [A-Evolve.md](../A-Evolve.md).

## 8. Evolving Agents in the Dark: Retrospective Harness Optimization via Self-Preference (RHO)
Pan, Liu, Lin, et al. · https://arxiv.org/abs/2606.05922

**Summary:** Most harness optimizers need a labeled validation set. **RHO needs none.** It picks a diverse coreset of hard tasks from *past trajectories*, re-solves them in parallel, and uses **self-validation and self-consistency** to analyze the results. It then proposes harness updates and picks the best by **pairwise self-preference**. One round raises SWE-Bench Pro from 59% to 78% with no external grading, and the gains hold over long sessions.

**Why it matters here:** For workflows where you can't easily build ground-truth tests (enterprise, video), this is how evolution can still work.

## 9. Self-Evolving Coding Agents (survey)
Zhou, Hu, Luo, et al. (Nanjing University) · https://arxiv.org/abs/2608.03392

**Summary:** Survey defining **self-evolving coding agents** and separating them from static coding agents and general self-evolving agents. Its taxonomy covers:
- **What evolves**: framework, memory, skills/tools, workflow/topology, environment/context.
- **When** evolution happens.
- **Which code-specific signals** drive it: tests, execution, repository context.

It also reviews benchmarks and products. Open challenges: feedback reliability, benchmark overfitting, **reversibility**, cost, safety and generalization.

**Why it matters here:** The best single overview for the coding test. Read it first to get the vocabulary and to place your harness in the taxonomy in your write-up.

## 10. Self-Evolving Coding Agents via Harness-Policy Optimization (Self-HPO)
Wei, Yao, Peng, et al. (Microsoft Research) · https://arxiv.org/abs/2610.22791

**Summary:** Argues that harness and model policy should **co-evolve**. Each round:
- **H-step**: the current policy analyzes its own failures and proposes harness candidates.
- **P-step**: the policy is RL-trained under the chosen harness.
- Hard tasks from training become the next harness search set.

Qwen3.5-35B-A3B goes from 57.8% to 64.8% average resolve rate across three coding benchmarks, and the joint gain exceeds the sum of harness-only and policy-only gains.

**Why it matters here:** You won't fine-tune the model in this test, but it shows where the field is going. The H-step alone is a clean recipe for model-proposed harness edits.

---

# Part 2: papers 11–20 (chosen for relevance)

## 11. A Programming Paradigm for Spatiotemporal Composability (Cordis)
Shi, Zhang, Cui (Peking University / DeepSeek-AI) · https://arxiv.org/abs/2608.25512 · code: https://github.com/cordiverse/cordis

**Summary:** The formal basis for Cordis. It splits dynamic composition into two problems:
- **Temporal composability:** removing a component fully reverts its side effects. Solved with **revertible effects**: every context change carries an inverse the runtime holds.
- **Spatial composability:** dependencies are declared and managed reactively. Solved with **reactive coeffects** that activate and deactivate components as the context changes.

Both are unified in one context type (the "context paradigm"). A calculus shows these properties carry from one component to a whole system. Cordis implements it, with a component loader, config reconciliation and hot module replacement. The abstract names self-evolving agent harnesses as a motivating use.

**Why it matters here:** This is the kernel the professor's framework is built on. It explains *why* hot-swapping and rolling back evolved plugins is safe. Read the intro and examples; skip the proofs on a first pass. See [Cordis.md](../Cordis.md).

## 12. Position: Agentic Evolution is the Path to Evolving LLMs
Lin, Lu, Shi, He, et al. · https://arxiv.org/abs/2602.00359 · code: https://github.com/A-EVO-Lab/a-evolve

**Summary:** Argues that static training can't keep up with changing deployment environments, and that more training or inference compute doesn't close that gap. Existing adaptation (fine-tuning, piling up memories) lacks the "strategic agency" to diagnose failures. Instead, **evolution itself should be run by an autonomous evolver agent**, instantiated as **A-Evolve**. Proposes the **evolution-scaling hypothesis**: adaptation capacity grows with the compute spent on evolution.

**Why it matters here:** The "why" behind A-Evolve, the skill-evolution piece of the stack. Short and readable. See [A-Evolve.md](../A-Evolve.md).

## 13. vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture
Zhang, Du, Feng, Fu, et al. · https://arxiv.org/abs/2612.20556

**Summary:** Harness bugs silently corrupt agents. Examples: tool results paired with the wrong call (burning tokens), or tool calls that keep changing files after the user cancels. The paper defines **async safety** as a correctness property and notes that **Pi and DeepSeek Harness** have repeatedly fixed bugs violating it. Its fix is a **micro-kernel split**: a small, formally verified (in Verus) per-session kernel holds the control state, while unverified host services do I/O. Applied to Pi and DeepSeek Harness, all 17,719 upstream tests still pass, all 63 failure scenarios are blocked, and 52% of 846 historical bugs are prevented, at about 1 ms per turn.

**Why it matters here:** The closest published match to the professor's "micro-kernel" description, applied directly to the Cordis-based DeepSeek Harness. If evolution rewrites harness code, a small, stable, verified core is what keeps the evolving parts from breaking the agent.

## 14. Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents
Barbaste, Darrigol, Vu, Wiltberger · https://arxiv.org/abs/2609.00006

**Summary:** A source-code study of **11 production coding harnesses** (Claude Code, Codex CLI, Gemini CLI, Mistral Vibe, OpenHands, Aider, Mini-SWE-Agent, Hermes, Pi, OpenCode, OpenClaw) plus one meta-harness. It defines a harness, maps **seven canonical subsystems** (minimal to maximal implementations), and catalogs 13 cross-cutting observations and **29 design patterns**. Notable findings:
- None import a general agent framework, and none use vector embeddings for code retrieval. The field runs on hand-written async loops.
- `SKILL.md` skills are more widely adopted than MCP (9 of 11 vs 8 of 11).
- Over one quarter, behavioral policy moved **from prompt text into configuration**.

It ends with 18 design recommendations and a **90-line minimum-viable-harness scaffold**.

**Why it matters here:** The best "what's inside a harness" reference, and the 90-line scaffold is a good starting point. It helps with the "tear it apart and explain each module" part of the test.

## 15. Model or Harness? An Interaction-Centric Taxonomy for Localizing Agent Failures
Raj, Gupta, Mahmoud, Dumitru, et al. · https://arxiv.org/abs/2607.28802

**Summary:** The same visible failure may need a model fix, a harness fix, an environment fix or a benchmark fix. This taxonomy assigns **41 failure modes** to an *edge between two components* (model, harness, user, tools, memory, environment) and a **fault side** that says where the repair belongs. Model-side failures point to post-training, harness-side failures to scaffolding or tool fixes, and environment or grader failures to evaluation redesign. LLM judges reproduce human labels well (Cohen's κ = 0.76).

**Why it matters here:** Your reflector should only try to fix **harness-side** failures. Model-side failures can't be fixed by editing the harness, and trying wastes evolution cycles. It also gives you vocabulary for the write-up.

## 16. ModularRSI: Modular and Generalizable Recursive Harness Self-Improvement
Wu, Ren, Li, Li, et al. · https://arxiv.org/abs/2609.14857

**Summary:** Three problems with harness self-improvement:
- Evolving on the eval benchmark mixes real improvements with benchmark-specific ones.
- Learning from single trajectories confuses systematic flaws with one-off details.
- Monolithic harnesses make it hard to tell which change did what.

Fixes:
- **Contrast** successful and failed runs of the same task, and aggregate evidence across tasks.
- Split the harness into **five modules** (Agent Loop, Tool Use, Observation Management, Context Management, Task Completion Detection), each evolved separately in a restricted scope and then merged.
- Evolve on **2,000 tasks disjoint from the eval benchmarks**.

Gains on unseen tasks on TB2.0 and SWE-Bench Verified, and they transfer across models.

**Why it matters here:** The five modules map naturally onto Cordis plugins. Contrasting success with failure on the same task is a strong reflector input.

## 17. Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents
Yi, Qian, Mao, Zhou, et al. · https://arxiv.org/abs/2611.36802

**Summary:** Skill edits can silently break behaviors that other tasks rely on. **SRT gives each skill a versioned regression suite**, generated from past trajectories as outcome, trace and negative checks with severity labels. Each proposed edit is checked against the suite, and a controller **commits, tries a bounded repair, or rolls back**. Retained accuracy improves by 8.3–11.4 points at a 0.8–1.5 point adaptation cost, with about 14% overhead. Keeping tests persistent beats regenerating them.

**Why it matters here:** A concrete design for the gate: per-skill tests versioned alongside the skill. That fits naturally with APM-managed `SKILL.md` files.

## 18. Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop
Fang, Wang, Xiao, Zhang, et al. · https://arxiv.org/abs/2611.39847

**Summary:** Explains why evolution loops improve early and then plateau. It tests three assumptions and finds each one breaks:
1. **Evaluation is noisy.** Re-scoring an *unchanged* system changes which questions fail, and at least half of accepted single-step gains are within that noise.
2. **Edits break things they didn't target**, because the components they change are shared.
3. **Repairs don't accumulate.** They decline to noise level while regressions persist.

Fixes: verified feedback, repair rounds and paired acceptance. Held-out accuracy rises 3–5 points with much lower variance. Advice: **evaluate each revision more than once and track repairs and regressions per question.**

**Why it matters here:** Directly applies to your eval design. Run each task several times, compare per task, and don't trust a single-run gain. It also bears on MemRL-style memory evolution.

## 19. Can Coding Agents Sustain Continual Evolution without Forgetting?
Zhao, Zhang, Li (Tsinghua) · https://arxiv.org/abs/2611.03219 · code: https://github.com/THU-Agent/continual-harness-evolution

**Summary:** Most harness-evolution work studies one task type. This paper evolves harnesses across **three SE datasets in six orders** using two methods (including Meta-Harness). **Catastrophic forgetting is severe.** With DeepSeek-V4-Flash, Meta-Harness reaches 94% on SWE-Bench, then drops to **32%** after five rounds of evolution on FeatureBench (−66% relative). The paper ends with insights for continual evolution.

**Why it matters here:** Uses the DeepSeek Flash model family the professor mentioned. If you'll get "a new harness a week", re-run earlier task sets after each evolution phase, and keep version tags so you can roll back.

## 20. Skill Dreaming: Evolving Repository Skills through Pull Request Streams
Song, Haque, Somasundaram, Turner, et al. · https://arxiv.org/abs/2610.36188

**Summary:** Repository-specific skills must keep up with changing code and conventions, and **pull requests record exactly that**. Skill Dreaming builds a per-repo skill library from **validated PRs**, refines it as new PRs land, and uses it to guide agents in implementing features *and* maintaining tests, docs, compatibility and conventions. It forms a loop: PRs → skills → better PRs. It integrates PR analysis, skill management, code execution and CI.

**Why it matters here:** The Git workflow (issue → branch → patch → tests → PR) the professor described *is* the PR stream. Merged PRs and CI results are a free, high-quality signal for evolving coding skills.

---

# Part 3: theory and hierarchical self-improvement

## 21. Self-Evolving Agent Harness
Wei, Guan, Zhu, Zhou, et al. · https://arxiv.org/abs/2610.18813 · code/materials: https://github.com/zgcagi/Harness-RSI

**Summary:** A 66-page formal treatment of **harness RSI**: revising prompts, memory, workflows and executable components with weights fixed, where accepted revisions persist. Its framework separates **update targets** from **proposal** and **admission** mechanisms. It distinguishes changes to interpreted state (prompts, memory) from changes to tools and code, repository-level control logic, and **plugin composition**. Search is treated as evolutionary optimization, and reliability is analyzed with continual PAC-learning. That gives:
- an expected generalization bound
- a **retention bound** tied to a regression budget
- a **high-probability admission rule using fresh, independent validation data**

It also covers safety and accountability: continual validation, and independent safeguards on runtime privileges and consequential actions.

**Why it matters here:** The theory behind the "gate on a fresh holdout" rule, and a clean vocabulary (target / proposal / admission) for describing your harness in the write-up. Its explicit "plugin composition" target category maps onto Cordis.

## 22. Hierarchical Self-Improvement: A Framework for Task-Specific Evolvable Agent Harnesses
Tailin Zhou · https://arxiv.org/abs/2608.08466 · code: https://github.com/TailinZhou/hsi

**Summary:** Each task family gets its **own harness**, hot-swapped across iterations through a fixed task-injection seam and rewritten from environment feedback. One frozen LLM works at **three levels**:
1. the **task harness** that does the work
2. an **evolver** that rewrites the harness
3. a **meta-evolver** that rewrites the *evolver's strategy code*, under a frozen outer anchor

Reasoning ("thinking") is off during task execution and on during self-modification, which isolates the harness's contribution. Using **DeepSeek-V4-Flash** on BALROG: +39.3 on BabyAI, +33.0 on Crafter, +25.0 on TextWorld, +15.0 on MiniHack, and strong held-out generalization. **No gain on tasks beyond the model's capability (NetHack).** The two stated limits are *feedback fidelity* (evolution needs informative rewards) and *backbone capability* (a harness can't fix what the model can't do).

**Why it matters here:** This closely matches the professor's framing: **a custom harness per workflow**, hot-swapped (Cordis-style), on the DeepSeek Flash model he gave the last cohort. The two limits are worth quoting in your write-up.

## Other papers on hierarchical self-improvement (not downloaded)
"Hierarchical" is used in three senses. All are relevant:

**A. Evolving the evolver (meta levels):** the sense HSI (#22) uses.
- **Self-Taught Optimizer (STOP)** (2023, 354 cites): a scaffolding program improves *itself*. The origin of "improve the improver". https://arxiv.org/abs/2310.02304
- **Gödel Agent** (2024, 252 cites): self-referential agent that rewrites its own logic. https://arxiv.org/abs/2410.04444
- **Darwin Gödel Machine** (2025, 602 cites): a coding agent edits its own codebase, which also improves its ability to self-edit. It validates each change on coding benchmarks and keeps an archive of variants. **The most influential precursor** to self-evolving coding harnesses. https://arxiv.org/abs/2505.22954
- **Huxley-Gödel Machine** (2025, 88 cites): shows benchmark score ≠ potential for further self-improvement, and selects agents by how well their *descendants* do. https://arxiv.org/abs/2510.21614
- **MILO** (Sep 2026): co-evolves harnesses *and* the search strategy (island-based evolution, an orchestrator that adapts the search, and rejected mutations used as negative evidence). Strong Terminal-Bench 2.1 results. https://arxiv.org/abs/2609.38349
- **VERSE** (Oct 2026): the optimizer evolves its own diagnosis and testing tools. It only helps when changes can be verified by running them. https://arxiv.org/abs/2610.02616

**B. Hierarchical evidence/knowledge:** aggregating lessons from task → repo → cross-repo.
- **Hierarchical Skill Evolution for Coding Agent** (Oct 2026): distills skills task → repository → cross-repository. https://arxiv.org/abs/2610.35616

**C. Hierarchical systems of agents:** evolution across layers of a multi-agent system.
- **HarnessNet** (Oct 2026): each agent has a local optimizer, and feedback propagates backward through a layered agent graph. https://arxiv.org/abs/2610.15221
- **ASGM: Agent System Gödel Machine** (Dec 2026): a whole multi-agent system rewrites its roles and coordination. https://arxiv.org/abs/2612.12732
- **FloWright: "It Takes Workflows to Evolve Better Workflows"** (Oct 2026): hierarchical, structure-aware rewards so several workflow roles co-evolve. https://arxiv.org/abs/2610.01026

---

## Other papers worth knowing (not downloaded)
- **A Survey of Self-Evolving Agents** (2025, revised 2026, ~500 cites): https://arxiv.org/abs/2507.21046. The general field survey (what/when/how to evolve).
- **Harness-R1**: RL-trains a dedicated harness editor from failure trajectories: https://arxiv.org/abs/2608.02276
- **Predict Before You Modify**: predicts an edit's effect before paying for evaluation: https://arxiv.org/abs/2610.13991
- **HarnessWorld** (Dec 2026): world model with multi-step look-ahead over harness edits: https://arxiv.org/abs/2612.15249
- **VERSE**: the optimizer evolves its own tools, and only helps when it can verify by running: https://arxiv.org/abs/2610.02616
- **Decide on a Copy, Act on Behalf**: a process sandbox for self-evolving agents: https://arxiv.org/abs/2612.20339
- **Evaluation-Free RSI for Coding Agents**: self-improvement without running tasks inside the loop: https://arxiv.org/abs/2611.21056

Summaries above are written from each paper's abstract. "—" in the cites column means OpenAlex had no count. Benchmark numbers are the authors' own claims.
