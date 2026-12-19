# Base models: GLM 5.3, DeepSeek V4.1 Flash, local models

> Back to [plan.md](plan.md)

**What the professor said** in the intro call: you'll get *"a key for models… a select number of runs"*, after which it shuts off. The likely model is **GLM 5.3**, or **DeepSeek 4.1 Flash** (given to the last batch). Both are too large to self-host. *"Self-evolution doesn't care about how powerful the model is"*: local models are fine as long as the harness improves. *"The harness should work with anything."*

**Implication:** keep the harness **provider-agnostic**. Put one model-client abstraction (OpenAI-compatible or Anthropic-compatible) behind config, develop and iterate on a cheap or local model, and **save the key's limited runs for real evaluations**.

---

## GLM-5.3 (Z.ai, formerly Zhipu AI)
- Released **Aug 2026**. Coding/agentic flagship, the same base as GLM-5.2 with improvements from post-training only.
- Text only, **1M-token context**, up to 128K output. Reportedly ~743B parameters (secondary source).
- Strong on coding and cyber benchmarks (vendor-reported). Weights were held back for a safety review, so check Hugging Face for status.
- API: Z.ai platform, which offers OpenAI-style and **Anthropic-compatible** endpoints (so it can sit behind Claude-Code-style harnesses).
- Links: docs https://docs.z.ai/guides/llm/glm-5.3 · HF https://huggingface.co/zai-org/GLM-5.3

## DeepSeek-V4.1-Flash
- Released **Sep 2026**. Multimodal MoE, **552B total / ~8B active (input), 16B (output)**, up to **1M context**. Reasoning effort is adjustable 1–100, with a much smaller KV cache than V4.
- API model name: `deepseek-flash` (OpenAI-compatible `https://api.deepseek.com`).
- Links: release notes https://api-docs.deepseek.com/news/news260910 · HF https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash · NVIDIA NIM https://build.nvidia.com/deepseek-ai/deepseek-v4.1-flash
- Also: DeepSeek Harness (built on Cordis) is from the same org. See [Cordis.md](Cordis.md).

## Local models (for cheap iteration)
- **Ollama**: easiest: `ollama pull qwen2.5-coder` (or any coder model), with an OpenAI-compatible server at `http://localhost:11434/v1`. https://ollama.com
- **vLLM**: high-throughput serving, `vllm serve <model>` → OpenAI-compatible API. https://docs.vllm.ai
- **LM Studio** / **llama.cpp** (`llama-server`): also OpenAI-compatible.
- Pick a coder-tuned open model that fits your RAM/GPU. Check current options on Hugging Face's leaderboards.

## Wiring pattern
```python
from openai import OpenAI
import os
client = OpenAI(base_url=os.environ["LLM_BASE_URL"], api_key=os.environ.get("LLM_API_KEY", "local"))
resp = client.chat.completions.create(model=os.environ["LLM_MODEL"], messages=[...])
```
| Env | Local | DeepSeek | GLM (Z.ai) |
|---|---|---|---|
| `LLM_BASE_URL` | `http://localhost:11434/v1` | `https://api.deepseek.com` | see Z.ai docs |
| `LLM_MODEL` | `qwen2.5-coder` | `deepseek-flash` | `glm-5.3` (verify) |

**Track runs:** log every call (model, tokens, cost, run id) in your trace store, both for evolution and to avoid burning the limited key.

## Open questions
- [ ] Which model will the key be for, how many runs, and is it per-call or per-task?
- [ ] Will the professor's assessment run on their model, or on whichever one you used?
