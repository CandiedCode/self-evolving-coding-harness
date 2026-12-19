# A-Evolve: skill evolution

> Back to [plan.md](plan.md)

## 1. What it is
A-Evolve (A-EVO-Lab) is a Python framework for **evolving any agent on any benchmark with any evolution algorithm**. Everything an agent can evolve (system prompt, skills, tools, memory) lives as **files in a workspace**. An LLM-driven evolver mutates those files, the agent reloads, and mutations are **gated** on held-out tasks and rolled back via git if they regress. It is the reference code for the position paper *"Agentic Evolution is the Path to Evolving LLMs"*.

**How the professor described it** in the intro call: *"A-Evolve for the Skill Evolution."*

## 2. Role in a self-evolving harness
**Layer: skills (and prompts, tools, memory).** This is the closest public analogue to the whole loop the professor described. Study its **Solve → Observe → Evolve → Gate → Reload** cycle as the template for your own harness.

## 3. Key concepts
| Term | Meaning |
|---|---|
| **Workspace** | A directory contract: `manifest.yaml`, `prompts/system.md`, `skills/*/SKILL.md`, `tools/`, `memory/*.jsonl` |
| **Evolver / EvolutionEngine** | Pluggable algorithm: `step(workspace, observations, history, trial) -> StepResult(accepted, score)` |
| **BenchmarkAdapter** | `get_tasks()` + `evaluate()` |
| **BaseAgent** | Your agent: `solve(task) -> Trajectory` |
| **Gate** | Validate a mutation on holdout tasks. If it regresses, `git` rollback. |
| **Versioning** | Every accepted mutation is git-tagged `evo-1`, `evo-2`, … |
| **EGL** | Evolutionary Generality Loss: convergence criterion |
| Built-in algorithms | `adaptive_evolve`, `adaptive_skill`, `skillforge`, `guided_synth`, plus GEPA and Meta-Harness (added later) |

## 4. How it works
```
          ┌──────── Solve: agent runs tasks, logs trajectories
          │         Observe: collect scores + traces
 cycle ───┤         Evolve: LLM edits workspace files (skills/prompts/memory)
          │         Gate: re-run holdout tasks; regress → git revert, else git tag evo-N
          └──────── Reload: agent picks up new workspace
```
Lesson from their MCP-Atlas example: **5 targeted skills beat 10 generic ones**. Evolution should create specific, evidence-backed skills.

## 5. Quickstart / reference
```bash
pip install a-evolve            # core (Python 3.11+)
pip install "a-evolve[anthropic]"   # Claude
pip install "a-evolve[swe]"     # SWE-bench
pip install "a-evolve[all]"
```
```python
import agent_evolve as ae

evolver = ae.Evolver(
    agent="swe-verified",       # built-in seed workspace, or path to yours
    benchmark="swe-verified",   # built-in benchmark adapter
)
results = evolver.run(cycles=10)
print(results.final_score, results.converged)
```
Bring your own agent: subclass `agent_evolve.protocol.base_agent.BaseAgent`, implement `solve`, pass `agent=MyAgent("./my_workspace")`.

Built-in benchmarks: `swe-verified`, `mcp-atlas`, `terminal-bench`, `skill-bench`, `cl-bench`. Providers: Anthropic, OpenAI, Bedrock.

**License:** CC BY-NC 4.0 (non-commercial). Fine for study and public research, but check before reusing it in anything commercial.

## 6. Links
- Repo: https://github.com/A-EVO-Lab/a-evolve
- PyPI: https://pypi.org/project/a-evolve/
- Position paper: *Agentic Evolution is the Path to Evolving LLMs* (Lin et al., 2026): https://arxiv.org/abs/2602.00359
- Read next in the repo: `QUICKSTART.md`, `DESIGN.md`, `docs/algorithms/*.md`

## 7. Open questions
- [ ] Does the professor's framework use A-Evolve's engine directly, or only its algorithms?
- [ ] How do A-Evolve's workspace files map onto APM `.apm/` primitives and Cordis plugins?
