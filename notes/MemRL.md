# MemRL: runtime RL on episodic memory ("MBRL" in the intro call)

> Back to [plan.md](plan.md). The professor said *"MBRL for the Context Memory Management, and Token Management"*. This note assumes MemRL (your call). "MBRL" normally means *Model-Based RL*, which is a different thing. Confirm with the professor.

## 1. What it is
MemRL keeps the LLM **frozen** and makes the agent's **episodic memory** the thing that learns. Each stored experience carries a learned **utility score (Q)**. Retrieval ranks memories by *similarity and usefulness*, and Q values update from task reward. The agent gets better at choosing which past experiences go into its context, without fine-tuning.

**How the professor described it** in the intro call: the layer for *context memory management and token management*.

## 2. Role in a self-evolving harness
**Layer: memory / context.** It decides which past traces or solutions go into the limited context window, and learns from outcomes which ones actually help. That gives you:
- less noise in context (fewer wasted tokens)
- continual improvement from traces with no weight updates
- a natural consumer of the harness's **trace capture**

## 3. Key concepts
| Term | Meaning |
|---|---|
| **Memory triplet** | `(z, e, Q)`: **intent** embedding, raw **experience** (a solution trace), learned **utility** |
| **Q-value** | Expected return of putting memory `m` in context for state `s`. Acts as a critic for retrieval. |
| **Two-phase retrieval** | Phase A: similarity recall. Phase B: value-aware re-rank. |
| **M-MDP** | Memory-based MDP: retrieval is the action, task reward is the signal |
| **Non-parametric** | No weight updates. Learning lives in the memory store. |

## 4. How it works
```
query ─embed─> z
Phase A: candidates = top-k1 memories with cos(z, z_i) > δ      (empty -> run without memory)
Phase B: score_i = (1-λ)·norm(sim_i) + λ·norm(Q_i)  -> keep top-k2 -> inject into context
run task -> reward r
update ONLY injected memories:   Q ← Q + α (r − Q)          (Monte-Carlo form of TD update)
store new experience (z_new, trace, Q=0)
```
Reported settings (from a summary of the paper, so verify): α≈0.3, λ≈0.5.

Benchmarks: HLE, BigCodeBench, ALFWorld, Lifelong Agent Bench. It beats RAG, Self-RAG, Mem0 and MemP baselines.

Minimal sketch to build your own:
```python
mem = []  # dicts: z (np.array), e (str), q (float)
def retrieve(z, k1=20, k2=3, delta=0.3, lam=0.5):
    cand = sorted([m for m in mem if cos(z, m["z"]) > delta], key=lambda m: -cos(z, m["z"]))[:k1]
    if not cand: return []
    s = zscore([cos(z, m["z"]) for m in cand]); q = zscore([m["q"] for m in cand])
    return [m for _, m in sorted(zip(((1-lam)*a + lam*b for a, b in zip(s, q)), cand), key=lambda t: -t[0])][:k2]
def update(used, r, alpha=0.3):
    for m in used: m["q"] += alpha * (r - m["q"])
```

## 5. Quickstart / reference
- Code (per the abstract): https://github.com/MemTensor/MemRL (not yet opened; check its README for install)
- For a coding harness, the reward can be **tests pass / fail** or a reviewer score.

## 6. Links
- Paper: *MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory* (Zhang et al., SJTU / MemTensor, Jan 2026): https://arxiv.org/abs/2601.03192
- HTML version: https://arxiv.org/html/2601.03192v2
- Explainer blog: https://datasciocean.com/en/paper-intro/mem-rl/
- Related context/memory systems for comparison: Mem0 https://github.com/mem0ai/mem0 · Letta (MemGPT) https://github.com/letta-ai/letta

## 7. Open questions
- [ ] Confirm "MBRL" = MemRL with the professor.
- [ ] What does "token management" mean in their framework: compaction, budgeting, caching?
- [ ] Where does the reward come from in their harness (verifier plugin)?
