# Overview: building a self-evolving harness

How the pieces named in the intro call fit together: **Cordis, APM, GEPA, AFlow, A-Evolve, MemRL, MCP**, plus a base model. Read this first, then go deeper with the per-tool notes. The study roadmap and checklist are in [plan.md](plan.md).

---

## 1. The core idea in three sentences

1. **Agent = base model + harness.** You don't train the model. You build everything around it: prompts, workflow, tools, memory, checks.
2. **A self-evolving harness rewrites its own parts** (skills, prompts, workflow code, memory) using **traces and scores from its own runs**.
3. It only counts as evolution if a **verifier proves it got better** on tasks it didn't learn from. Otherwise it is just drifting. That's why *self-evaluation* is the foundation, not an add-on.

> *"Self-evolving versus non-self-evolving is the code of the harness fundamentally changing with time… If you rewrite it with garbage, it's only going to self-evolve in the wrong direction."* (intro call)

---

## 2. Anatomy: what's inside the harness

```mermaid
flowchart TB
    task["Task + context<br/>(e.g. GitHub issue)"]
    model{{"Base model<br/>GLM 5.3 / DeepSeek V4.1 Flash / local"}}
    result["Patch / PR"]

    subgraph harness["Harness (Cordis runtime: everything is a plugin)"]
        direction TB
        policy["Policy & routing"]
        tools["Tools (MCP)"]
        prompts["Prompts (GEPA)"]
        workflow["Workflow (AFlow)"]
        skills["Skills (A-Evolve)"]
        memory["Memory & tokens (MemRL)"]
        traces[("Trace capture")]
        verify{"Verification<br/>tests / CI / review"}
        versioning[("Versioning<br/>APM + git")]
    end

    task --> harness
    harness <-->|prompts / completions| model
    harness --> result
```

| Part | Job | Tool from the call |
|---|---|---|
| **Runtime / kernel** | Hosts everything as hot-swappable plugins | **Cordis** → [Cordis.md](Cordis.md) |
| **Policy & routing** | Which step or tool runs next, what's allowed | Cordis plugin (yours) |
| **Tools** | Act on the world: git, tests, files, GitHub | **MCP** → [MCP.md](MCP.md) |
| **Prompts** | Wording of each step's instructions | **GEPA** → [GEPA.md](GEPA.md) |
| **Workflow** | Order and control flow of steps | **AFlow** → [AFlow.md](AFlow.md) |
| **Skills** | Reusable procedures the agent loads on demand | **A-Evolve** → [A-Evolve.md](A-Evolve.md) |
| **Memory & tokens** | Which past experience enters the context window | **MemRL** → [MemRL.md](MemRL.md) |
| **Trace capture** | Record of everything that happened | Cordis plugin (yours) |
| **Verification** | Was the result good? Produces the score. | Tests / CI / reviewer (yours) |
| **Versioning** | Every evolved state is pinned and reversible | **APM + git** → [APM.md](APM.md) |
| **Base model** | Makes the predictions | GLM 5.3 / DeepSeek V4.1 Flash / local → [models.md](models.md) |

Notice that only the model is "given". **Everything in the harness box is something you can evolve.**

---

## 3. The loop: how it gets better

```mermaid
flowchart TD
    run["1. RUN<br/>agent solves tasks"] --> trace[("2. TRACE<br/>log every step")]
    trace --> verify{"3. VERIFY<br/>tests / CI / review"}
    verify --> reflect["4. REFLECT<br/>LLM proposes ONE change"]
    reflect -->|candidate| gate{"5. GATE<br/>re-run holdout tasks"}
    gate -->|better| version[("6. VERSION<br/>git tag evo-N + APM")]
    gate -->|worse| rollback["ROLLBACK<br/>dispose plugin, git revert"]
    version --> reload["7. HOT RELOAD<br/>Cordis swaps plugin"]
    reload -->|next cycle| run
    rollback -->|keep old version| run
```

If a proposed change **makes things worse, it is rolled back**. If it **helps, it is kept**, tagged and hot-reloaded.

| Stage | What happens | Built with |
|---|---|---|
| 1. **Run** | Agent solves a batch of tasks (for coding: issue → branch → patch → tests → review → PR) | Cordis plugins + MCP tools + model |
| 2. **Trace** | Log every prompt, tool call, output, token count and cost | Trace plugin (JSONL is fine) |
| 3. **Verify** | Score each run: tests pass? CI green? review OK? | Verifier plugin |
| 4. **Reflect** | An LLM reads the *failing* traces and proposes **one** targeted change | A-Evolve / AFlow / GEPA-style evolver |
| 5. **Gate** | Re-run **held-out** tasks with the change. Better → keep, worse → reject. | Eval harness |
| 6. **Version** | Commit and tag (`evo-N`), with sources under APM | git + APM |
| 7. **Hot reload** | Swap the changed plugin into the running agent | Cordis HMR / `fiber.restart()` |

Rules of thumb that every one of these tools follows:
- **One change at a time**, so you know what caused the improvement.
- **A held-out set the reflector never sees**, so you measure generalization and not memorization.
- **Every change is reversible**, so a bad mutation costs one gate run, not a broken harness.

```python
# The whole idea in ~20 lines (framework-agnostic pseudocode)
version = load("evo-0")
for cycle in range(N):
    traces = [run(version, t) for t in train_tasks]            # 1-2
    scored = [(tr, verify(tr)) for tr in traces]               # 3
    change = reflect(version, [tr for tr, s in scored if s < 1])  # 4: one proposal
    candidate = apply(version, change)
    if score(candidate, holdout) > score(version, holdout):    # 5: gate
        version = commit_and_tag(candidate)                    # 6
        hot_reload(version)                                    # 7
    else:
        discard(candidate)                                     # rollback
    log(cycle, change, score(version, holdout))                # this is your report
```

---

## 4. Why Cordis is the base: safe self-modification

A harness that edits its own code needs two guarantees: **(a)** you can swap a part in without restarting, and **(b)** you can take it out again and leave *nothing* behind. Cordis provides both.

```mermaid
sequenceDiagram
    participant E as Evolver
    participant V1 as skill plugin v1
    participant C as Context (ctx.tools / events / prompts)
    participant V2 as skill plugin v2
    participant G as Gate
    Note over V1,C: v1 ACTIVE: its registrations are effects with disposers
    E->>V1: writes skill v2 (file changed)
    V1->>C: fiber.dispose(): run disposers in reverse
    Note over C: v1 tools, listeners, prompt fragments removed
    V2->>C: apply(ctx): register new tools, listeners, fragments
    Note over V2: LOADING → ACTIVE (no restart)
    G->>V2: holdout score worse?
    V2->>C: dispose v2
    V1->>C: re-apply v1 (rollback = same operation in reverse)
```

- **Everything is a plugin** with `apply(ctx)`. Plugins find each other through services on the context (`ctx.tools`, `ctx.prompts`, …), never through direct imports, so any one can be replaced.
- **Every registration is an effect with a disposer.** `ctx.on(...)`, `ctx.provide(...)`, `ctx.tools.register(...)` and `ctx.effect(...)` all record how to undo themselves.
- **Unloading runs the disposers** (reverse order), so the old version's tools, listeners and prompt fragments disappear completely.
- **HMR** disposes the old fiber and applies the new module while the agent keeps running.
- **Rollback is the same operation in reverse**, which is what makes the gate cheap.

The theory behind this is in the Cordis paper (*revertible effects* + *reactive coeffects*). Lifecycle details and code are in [Cordis.md](Cordis.md).

**Design implication:** make each evolvable unit its own plugin, e.g. one plugin per skill, one for the workflow and one per prompt set. Then "evolve X" = "edit X's file, hot-reload X's plugin".

---

## 5. The four optimizers: what each one evolves

```mermaid
flowchart TB
    traces[("Traces + scores<br/>(from verify)")]
    traces --> aflow["AFlow<br/>MCTS over workflow code"]
    traces --> gepa["GEPA<br/>prompt optimization"]
    traces --> aevolve["A-Evolve<br/>skill mutation + gating"]
    traces -->|reward r| memrl["MemRL<br/>Q-value retrieval"]

    subgraph ws["Harness workspace (versioned with APM + git)"]
        wf["workflow.py"]
        pr["prompts/*.md"]
        sk["skills/*/SKILL.md"]
        mem["memory.jsonl<br/>(intent, experience, Q)"]
    end

    aflow -->|edit control flow| wf
    gepa -->|rewrite wording| pr
    aevolve -->|add / refine skill| sk
    memrl -->|"Q ← Q + α(r − Q)"| mem
```

All four learn from the **same traces and scores**. They differ in **which file they rewrite**:

| Optimizer | Evolves | Mechanism | Signal it needs |
|---|---|---|---|
| **AFlow** | Workflow **code** (step graph, loops, retries) | MCTS over code edits: pick a workflow, LLM modifies it, evaluate, back-propagate | Score per workflow on a validation set |
| **GEPA** | Prompt **wording** | Reflect on failures in natural language, mutate prompts, keep a Pareto front across tasks | Per-task scores + failure text |
| **A-Evolve** | **Skills** (and prompts/tools/memory files) | Solve → Observe → Evolve → **Gate** → Reload. Git-tag each accepted mutation. | Benchmark adapter with `evaluate()` |
| **MemRL** | **Memory utilities** (no files rewritten, just Q-values) | Two-phase retrieval; `Q ← Q + α(r − Q)` on memories that were used | A reward per task (tests pass = 1) |

A sensible order to add them: **A-Evolve-style skill evolution first** (biggest, most visible wins, and it brings the gate) → **MemRL** (cheap, no code rewriting) → **prompt optimization** → **AFlow** (most expensive: each candidate needs a full evaluation).

---

## 6. Memory and tokens: MemRL

The context window is the scarcest resource. MemRL decides **which past experiences are worth spending tokens on** and learns that from outcomes:

```mermaid
flowchart TD
    q(["New task → embed intent z"]) --> a
    store[("Episodic memory<br/>(z_i, experience_i, Q_i)")] --> a
    a["Phase A: similarity recall<br/>top-k1 where cos(z, z_i) > δ"] -->|candidates| b
    b["Phase B: value-aware re-rank<br/>(1−λ)·sim + λ·Q → top-k2"] -->|inject into context| llm
    llm["Frozen LLM + selected memories<br/>solves task"] --> r{"Verifier → reward r"}
    r --> u["Update ONLY used memories<br/>Q ← Q + α(r − Q)<br/>store new trace with Q = 0"]
    u -->|learned utility| store
```

- **Phase A** recalls by similarity: "this looks like that earlier task".
- **Phase B** re-ranks by **learned utility Q**: "and that memory actually helped last time".
- After the verifier scores the run, **only the memories that were injected** get their Q updated, and the new trace is stored with Q = 0.
- The model stays frozen. All learning lives in the memory store, so it is cheap, continuous and needs no retraining.

For a coding harness, a "memory" can be a previous fix trace for a similar failing test. Q learns which past fixes are good templates.

---

## 7. Versioning: APM + git

Evolution creates many versions, so you need to know **exactly what each version loaded** and be able to go back:

```mermaid
flowchart TD
    evolver{{"Evolver"}} -->|1. edit SKILL.md| apm

    subgraph src["Source of truth (commit this)"]
        manifest["apm.yml"] -->|resolve| lock["apm.lock.yaml<br/>(pins + SHA-256)"]
        apm[".apm/ skills, prompts,<br/>instructions, hooks"]
    end

    subgraph out["Deployed output (don't hand-edit)"]
        claude[".claude/ CLAUDE.md"]
        agents[".agents/ AGENTS.md"]
    end

    apm -->|2. apm install / compile| out
    src --> gate{"Gate passed?"}
    gate -->|3. commit + tag evo-N| git[("git history")]
    claude -.->|hand-edited? → drift error| audit{"apm audit"}
```

- The evolver edits **sources** (`.apm/skills/...`, prompts, instructions), **never** the deployed copies (`.claude/`, `AGENTS.md`).
- `apm install` / `apm compile` regenerate the deployed files, and `apm.lock.yaml` pins dependencies with hashes.
- A passing gate → **commit + `git tag evo-N`**. A release is a tag.
- `apm audit` catches drift, i.e. anything edited outside the source of truth. This protects the integrity of your evolution history.
- The professor says APM is used "with Band-Aids" for now, so expect their package to wrap it.

---

## 8. Self-evaluation: the part everything depends on

Every optimizer above is only as good as its **score**. Bad scores mean confident evolution in the wrong direction. For a coding harness:

| Layer | Example signal | Notes |
|---|---|---|
| Hard checks | Hidden unit tests pass, build/lint/type-check clean | Most trustworthy. Use as the primary metric. |
| Process | Steps, tokens, cost, wall time per solved task | Evolution should improve these too |
| Scope | Diff size, files touched outside the issue's area | Penalizes "fix by rewriting everything" |
| Review | LLM-as-judge on the patch, with a rubric | Useful, but noisy. Never the only signal. |

Set up the eval **before** turning on evolution:
- **Train tasks** feed the reflector.
- **Holdout tasks** are used only by the gate.
- An optional **final test set** is touched once, for the write-up.
- Run each task **several times**, because model outputs vary. Compare means, not single runs.
- Plot **score vs version**. That chart, plus a log of *what changed and why*, is the deliverable the professor is looking for.

---

## 9. Putting it together: a build order

1. **Skeleton on Cordis**: plugins for `llm` (model client), `tools` (MCP: git, pytest, fs), `workflow` (issue → patch → test → review), `trace`, `verify`.
2. **Eval set**: 10–30 small bugs with failing tests, split train/holdout. Get a baseline score for `evo-0`.
3. **Versioning**: put skills and prompts under `.apm/`, commit, tag `evo-0`.
4. **First evolution loop**: reflect on failures → edit one skill → gate on holdout → tag or revert → hot-reload.
5. **Add MemRL** for experience retrieval.
6. **Add prompt optimization** (GEPA-style) and then **AFlow** for workflow search.
7. **Ablate**: turn each optimizer off and measure what it contributed. This is how you show you understand the harness and not just run it.

## 10. Key terms

| Term | Meaning |
|---|---|
| **Trace** | A step-by-step record of one run |
| **Verifier** | Turns a trace or outcome into a score |
| **Reflector / evolver** | LLM that proposes changes from failing traces |
| **Gate** | Accept/reject a change by scoring on held-out tasks |
| **Holdout** | Tasks the reflector never sees, used to measure real improvement |
| **Effect / disposer** | A Cordis registration and its undo function |
| **Hot reload (HMR)** | Swap a plugin while running |
| **Skill** | A reusable procedure file (`SKILL.md`) |
| **Q-value** | MemRL's learned usefulness of a memory |
| **Pareto front** | GEPA's set of prompts that are each best at something |
| **MCTS** | AFlow's tree search over workflow variants |

---

### Links
- Study roadmap and checklist: [plan.md](plan.md)
- Tool notes: [Cordis](Cordis.md) · [APM](APM.md) · [GEPA](GEPA.md) · [AFlow](AFlow.md) · [A-Evolve](A-Evolve.md) · [MemRL](MemRL.md) · [MCP](MCP.md) · [models](models.md)
