# Reference harnesses: Pi, Hermes Agent, Cline

> Back to [plan.md](plan.md)

**Context from the intro call:** you named Pi and Hermes as harnesses. The professor said that building *"a new version of Hermes / Pi that's self-evolving… many people have done that"*, and that teams like Cline or Hermes *"hand-code a bunch of rules into a workflow… that takes ages"*. In the professor's approach, the framework **learns** the workflow instead. Use these as **starting points and baselines**, not as the final answer.

Definitions to keep straight:
- **Static harness**: fixed rules and code.
- **Dynamic harness**: makes runtime decisions (triage, routing) but its code doesn't change.
- **Self-evolving harness**: *the harness's code/prompts/skills change over time* based on traces and feedback, and get verifiably better.

---

## Pi (pi.dev)
- **What:** a minimal, open-source terminal coding agent by Mario Zechner (libGDX author), now under Earendil. Core = **4 tools (read, write, edit, bash)** + a short system prompt. Everything else is added through **extensions**. MIT.
- **Packages:** `pi-ai` (unified multi-provider LLM API), `pi-agent-core` (agent loop), `pi-tui`, plus the coding-agent CLI. It powers OpenClaw's agent.
- **Why study it:** the smallest readable agent loop, a great base to make self-evolving (small surface, extensible). An APM target exists (`pi`).
- **Install:** `npm i -g @earendil-works/pi-coding-agent` (formerly `@mariozechner/pi-coding-agent`, so check the README)
- Links: https://pi.dev · design write-up: https://mariozechner.at/posts/2025-11-30-pi-coding-agent/ · Armin Ronacher on Pi: https://lucumr.pocoo.org/2026/1/31/pi/

## Hermes Agent (Nous Research)
- **What:** an open-source "self-improving" agent. It **creates skills autonomously** after complex tasks and refines them during use. Skills follow the agentskills.io standard. MIT. Improvement happens at the **agent layer** (skills/prompts), not in model weights.
- **Companion repo `hermes-agent-self-evolution`:** optimizes Hermes' skills, prompts, tool descriptions and code with **DSPy + GEPA**. This is very close to the assignment, so read it closely.
- **Install:** `pip install hermes-agent` (see docs)
- Links: https://github.com/NousResearch/hermes-agent · docs https://hermes-agent.nousresearch.com/docs · https://github.com/NousResearch/hermes-agent-self-evolution

## Cline
- **What:** an open-source autonomous coding agent for VS Code (plus CLI). It plans and acts with human-in-the-loop approvals for file edits and commands, supports many providers, MCP integration and `.clinerules`. Apache-2.0.
- **Why study it:** a mature, **hand-coded** harness. A good example of policy/permissions (approve each action), checkpoints and rollback UX, which are the pieces a self-evolving harness still needs.
- Links: https://github.com/cline/cline · https://cline.bot · docs https://docs.cline.bot

---

## Comparison
| | Pi | Hermes Agent | Cline |
|---|---|---|---|
| Language | TypeScript | Python | TypeScript |
| Interface | Terminal | CLI / multi-platform | VS Code + CLI |
| Philosophy | Minimal core + extensions | Self-improving via skills | Full-featured, human-approved |
| Self-evolving? | No (you'd add it) | Partly (skill creation; GEPA repo) | No |
| Best use for the test | Base to extend | Prior art to compare against | Baseline + permission patterns |

## Other prior art worth a skim
- DeepSeek Harness (Cordis-based): https://github.com/deepseek-ai/deepseek-harness, see [Cordis.md](Cordis.md)
- SWE-agent (coding agent + SWE-bench tooling): https://github.com/SWE-agent/SWE-agent
- OpenHands: https://github.com/All-Hands-AI/OpenHands
