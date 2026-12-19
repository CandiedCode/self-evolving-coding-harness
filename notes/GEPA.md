# GEPA: reflective prompt evolution

> Back to [plan.md](plan.md)

## 1. What it is
GEPA (*Genetic-Pareto*) is an optimizer for the **text parts of an AI system**: prompts, instructions, tool descriptions, and with newer APIs any text artifact, including code. It runs the system, has an LLM **reflect in natural language on the execution traces and feedback**, proposes improved text, and keeps a **Pareto front** of candidates: every candidate that is best on at least one task survives. It ships as a standalone library (`gepa`) and as a DSPy optimizer (`dspy.GEPA`).

**How the professor described it** in the intro call: the **prompt-management** layer of the framework.

## 2. Role in a self-evolving harness
**Layer: prompts (and other text components).** GEPA tunes the *wording* of each step, while AFlow tunes the *order of steps* and A-Evolve tunes the *skills*. Its key idea is the one every layer of a self-evolving harness depends on: **a verifier that explains *why* something failed is far more useful than a bare score.** GEPA turns that explanation into the next prompt edit.

## 3. Key concepts
| Term | Meaning |
|---|---|
| **Candidate** | A mapping of component name → text (e.g. `{"system_prompt": "..."}`) |
| **Reflective mutation** | A reflection LLM reads traces + feedback for one component and rewrites its text |
| **Textual feedback / "Actionable Side Information"** | Error messages, failed tests, logs, constraint violations: the text analogue of a gradient |
| **Pareto front** | Every candidate that is best on ≥1 validation instance. Parents are sampled from it in proportion to coverage. |
| **Minibatch check** | A new candidate is first tried on a small batch, and only scored on the full validation set if it improves |
| **System-aware merge** | Optional: combine the best modules from different lineages |
| **Budget** | `max_metric_calls`: the total number of evaluations allowed |
| **Adapter** | Plugs GEPA into your system: `evaluate()` + `make_reflective_dataset()` |

## 4. How it works
```
pool = {seed}
until budget spent:
    parent   = sample from Pareto front (weighted by how many tasks it wins)
    batch    = sample minibatch of train tasks
    traces   = run(parent, batch)  -> scores + textual feedback
    module   = pick one component to improve
    child    = reflection_lm("here is the current text, the traces and what went wrong; propose better text")
    if score(child, batch) > score(parent, batch):
        evaluate child on validation set; add to pool / Pareto front
return best candidate on validation
```
Why it works: one rollout with a rich explanation teaches more than many rollouts with a single number. The Pareto front keeps **specialists** alive instead of collapsing to one local optimum.

Reported results (paper abstract): vs GRPO (RL), about **+6% on average and up to +20%, with up to 35× fewer rollouts**. vs MIPROv2 (DSPy's previous optimizer), **>10%** (e.g. +12% on AIME-2025).

## 5. Quickstart / reference
```bash
pip install gepa          # standalone (Python 3.10–3.14 for some extras)
pip install dspy          # includes dspy.GEPA
```

Standalone (verbatim from the README):
```python
import gepa

trainset, valset, _ = gepa.examples.aime.init_dataset()

seed_prompt = {
    "system_prompt": "You are a helpful assistant. Answer the question. "
                     "Put your final answer in the format '### <answer>'"
}

result = gepa.optimize(
    seed_candidate=seed_prompt,
    trainset=trainset,
    valset=valset,
    task_lm="openai/gpt-4.1-mini",
    max_metric_calls=150,
    reflection_lm="openai/gpt-5",
)

print("Optimized prompt:", result.best_candidate['system_prompt'])
```

Optimize any text artifact (e.g. a harness file), verbatim from the README:
```python
import gepa.optimize_anything as oa
from gepa.optimize_anything import optimize_anything, GEPAConfig, EngineConfig

def evaluate(candidate: str) -> float:
    result = run_my_system(candidate)
    oa.log(f"Output: {result.output}")      # Actionable Side Information
    oa.log(f"Error: {result.error}")         # feeds back into reflection
    return result.score

result = optimize_anything(
    seed_candidate="<your initial artifact>",
    evaluator=evaluate,
    objective="Describe what you want to optimize for.",
    config=GEPAConfig(engine=EngineConfig(max_metric_calls=100)),
)
```

DSPy:
```python
import dspy

optimizer = dspy.GEPA(
    metric=your_metric,          # return dspy.Prediction(score=..., feedback="why it failed")
    max_metric_calls=150,
    reflection_lm="openai/gpt-5",
)
optimized_program = optimizer.compile(student=MyProgram(), trainset=trainset, valset=valset)
```
If the metric returns no feedback, GEPA falls back to *"This trajectory got a score of {score}."*. Always return feedback.

**For a coding harness**, the feedback can be: the failing test names and assertion messages, the stack trace, the lint output, or the reviewer's comments. Swap in `task_lm` / `reflection_lm` for your provider ([models.md](models.md)). Both accept LiteLLM-style model strings.

Built-in adapters worth knowing: **DefaultAdapter** (system prompt), **DSPy Full Program** (whole programs, including control flow), **MCP Adapter** (tool descriptions + system prompt), **TerminalBench** (terminal-agent system prompt), **LangChain/LangGraph**.

## 6. Links
- Paper: *GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning* (Agrawal et al., 2025, revised Feb 2026, ICLR 2026 oral per the authors): https://arxiv.org/abs/2507.19457
- Code: https://github.com/gepa-ai/gepa
- DSPy docs: https://dspy.ai/api/optimizers/GEPA/overview/
- Used by: A-Evolve (built-in algorithm), [A-Evolve.md](A-Evolve.md); Nous Research's `hermes-agent-self-evolution` (skills, prompts, tool descriptions)
- Related: Meta-Harness (same DSPy group), which searches over harness *code* using full traces. See [papers/README.md](papers/README.md).

## 7. Open questions
- [ ] Does the professor's framework call GEPA directly, through DSPy, or via A-Evolve?
- [ ] Which components are exposed to GEPA: system prompt only, per-step prompts, tool descriptions, skills?
- [ ] What feedback does their verifier return, and is it rich enough for reflection?
