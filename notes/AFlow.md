# AFlow: automated agentic workflow optimization

> Back to [plan.md](plan.md)

## 1. What it is
AFlow (from the MetaGPT / FoundationAgents team, ICLR 2025 oral) **automatically searches for the best agentic workflow** for a task. A workflow is represented as **code**: LLM-call nodes connected by edges and control flow. AFlow uses **Monte Carlo Tree Search (MCTS)** with an LLM as the code mutator, evaluates each workflow on a validation set, and keeps the best. Its found workflows beat hand-designed ones, and let smaller, cheaper models match larger ones.

**How the professor described it** in the intro call: *"AFLOW for the flow-optimized workflow optimization."*

## 2. Role in a self-evolving harness
**Layer: workflow / control flow.** It decides *how* the agent sequences its steps (plan → code → test → review → retry). It doesn't touch the wording of each step. For the coding test, the Git workflow (issue → branch → patch → tests → review → PR) is the workflow AFlow-style search would tune.

## 3. Key concepts
| Term | Meaning |
|---|---|
| **Node** | One LLM invocation: model, prompt, temperature, output format |
| **Edge / code** | Python code connecting nodes. Allows loops, conditionals, parallelism. |
| **Operator** | Reusable node combos: `Generate`, `Format`, `Review`, `Revise`, `Ensemble` (self-consistency), `Test`, `Programmer` |
| **Workflow** | Code graph of nodes + operators. This is the search space. |
| **MCTS** | Select a promising workflow → LLM expands (modifies the code) → execute/evaluate → backpropagate the score |
| **Experience** | Log of past modifications + score deltas, fed to the optimizer LLM so it doesn't repeat failures |

## 4. How it works
```
init: blank / template workflow W0
loop N rounds:
  select parent W from tree    (soft mixed prob: score-weighted + exploration)
  optimizer LLM reads W's code + experience log → proposes W' (one modification)
  run W' on validation set (several runs) → score
  record (W → W', Δscore) as experience; add W' to tree
return best W
```
Lessons that carry over to any self-evolving harness: **workflows as code**, **one change at a time**, **evaluate on a held-out set**, **remember what failed**.

## 5. Quickstart / reference
AFlow ships inside MetaGPT and as a standalone repo:
```bash
git clone https://github.com/FoundationAgents/AFlow && cd AFlow
pip install -r requirements.txt
# configure LLM keys in config (see README), then e.g.
python run.py --dataset MATH
```
Datasets in the paper: HumanEval, MBPP (code), GSM8K, MATH, HotpotQA, DROP. **HumanEval/MBPP** are the relevant ones for a coding harness. Check the README for the exact current CLI flags.

## 6. Links
- Paper: *AFlow: Automating Agentic Workflow Generation* (Zhang et al., ICLR 2025): https://arxiv.org/abs/2410.10762
- Code: https://github.com/FoundationAgents/AFlow
- MetaGPT (parent project): https://github.com/FoundationAgents/MetaGPT
- Related: ADAS (*Automated Design of Agentic Systems*): https://arxiv.org/abs/2408.08435

## 7. Open questions
- [ ] Does their framework run AFlow search offline, then freeze the result, or keep optimizing continuously as traces come in?
- [ ] What's the validation set / scoring function for the coding test?
