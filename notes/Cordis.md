# Cordis: the plugin "micro-kernel" base

> Back to [plan.md](plan.md). Heard in the intro call as "Cordus", "CARDIS" or "Quartus". It is **Cordis**.

## 1. What it is
Cordis is a TypeScript/Node.js framework. It describes itself as a *"Meta-Framework of Spatiotemporal Composability"*. Every capability, including tools, LLM providers, sessions, prompt fragments and listeners, is a **plugin** mounted into a shared **context**. Any plugin can be loaded, unloaded or hot-swapped at runtime, and its side effects are fully reverted when it leaves. It is the plugin framework under **DeepSeek Harness**.

**How the professor described it** in the intro call: a "micro-kernel running modular code" and "the framework we're going to use". Things to study: *"everything is a plugin, plugin life cycles, how different events work, how do you do hot swaps, automatic teardowns, how is it backward compatible / reversible."* None of the Cordis sources call it a "micro-kernel". That is the professor's word for "small core + everything is a plugin".

## 2. Role in a self-evolving harness
**Layer: kernel / runtime.** Self-evolution means the harness rewrites its own code. Cordis makes that safe:
- a changed plugin (a new tool, prompt or skill) can be **hot-reloaded** without restarting the agent
- a bad mutation can be **unloaded**, and everything it registered is undone automatically
- dependencies are declared (`inject`), so swapping one plugin re-activates the ones that depend on it

## 3. Key concepts
| Term | Meaning |
|---|---|
| **Context (`ctx`)** | Container and service registry. Services sit at stable keys (`ctx.tools`, `ctx.llm`, `ctx.sessions`). Plugins look up by key, never import implementations. `ctx.extend()`, `ctx.isolate()` and `ctx.intercept()` create scoped child contexts. |
| **Plugin** | A function, an object with `apply(ctx)`, or a `Service` subclass. It can declare `inject` (dependencies) and `name`. |
| **Service** | `ctx.provide(name, value)` registers an implementation owned by the current fiber and returns a disposer. |
| **inject** | Declared service dependencies. The plugin stays PENDING until they exist. Load order comes from dependencies, not config order. |
| **Fiber** | One loaded instance of a plugin: lifecycle state, config and effects. `ctx.fiber`. |
| **Effect** | `ctx.effect(fn)` runs `fn` now and collects the disposer it returns. The disposer runs on unload. This is how teardown becomes automatic. |
| **Disposable** | The cleanup function an effect returns. It may be async. |
| **Events** | Typed via TS declaration merging. Dispatch modes: `emit` (fire and forget), `parallel` (awaited, concurrent), `serial` (awaited, ordered, returns a value), `bail` (stop at the first non-undefined result), `waterfall` (middleware with `next()`). |
| **Scope / isolate** | `ctx.isolate(name)` gives a service name its own scope, e.g. sandboxed subagents. |

## 4. How it works
**Fiber lifecycle**
```
PENDING ──(deps ready)──> LOADING ──(apply ok)──> ACTIVE ──(dispose)──> UNLOADING ──> DISPOSED
                               └──(apply/config throws)──> FAILED
```
- `fiber.dispose()` unloads, awaits all disposers (reverse registration order) and recursively unloads child plugins.
- `fiber.restart()` = dispose + reload with the current config. `fiber.update(config)` applies a new config.

**Automatic teardown**: anything registered through Cordis APIs is an effect: `ctx.on(...)`, `ctx.plugin(child)`, `ctx.provide(...)`, and harness registries like `ctx.tools.register(...)`. Resources Cordis doesn't own (timers, sockets, file watchers) must go inside `ctx.effect()` and return a disposer.

**Hot swap (HMR)**: the HMR plugin (`@deepseek-ai/dsh-hmr`, which needs the timer plugin) watches files. On save it **disposes the old fiber**, so all its effects roll back, then **re-applies the new module**. Config entries with `id` let the loader reconcile changes. `disabled: true` unloads without deleting.

**Theory (paper)**: *temporal composability* means removing a component completely reverts its side effects (**revertible effects**: every context change carries an inverse). *Spatial composability* means dependencies are declared and managed reactively (**reactive coeffects**). The paper proves these properties compose from components to the whole system, which is why "self-modifying" is safe.

## 5. Quickstart / reference
Cordis is **vendored** into deepseek-harness (`vendor/cordis`). The import name in docs is `@deepseek-ai/cordis`. I could not verify a public npm install command, so start from the deepseek-harness repo.

```bash
git clone https://github.com/deepseek-ai/deepseek-harness && cd deepseek-harness
pnpm install
# tutorial runs plugins via:  node --import tsx ../../vendor/cordis/bin.js
```

First plugin (verbatim from tutorial 01):
```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello'

export function apply(ctx: Context) {
  console.log('hello from my first plugin')
}
```
`cordis.yml`:
```yaml
- name: './hello.ts'
```

Lifecycle pattern (paraphrased from tutorial 02):
```ts
export function apply(ctx: Context) {
  ctx.effect(() => {
    const timer = setInterval(() => console.log('heartbeat'), 1000)
    return () => { clearInterval(timer); console.log('heartbeat cleaned up') }
  })
  ctx.on('some-event', (...args) => { /* auto-removed on unload */ })
}
```

## 6. Links
- Repo: https://github.com/cordiverse/cordis (MIT; API "not yet stable")
- Cordis primer (Chinese): https://deepseek-harness.github.io/deepseek-harness/reference/cordis-primer
- Context API: https://deepseek-harness.github.io/deepseek-harness/reference/cordis-api/context
- Fiber API: https://deepseek-harness.github.io/deepseek-harness/reference/cordis-api/fiber
- Tutorial index: https://deepseek-harness.github.io/deepseek-harness/develop/cordis-tutorial/
  - 01 first plugin · 02 lifecycle & effects · 06 composition & HMR
- Paper: *A Programming Paradigm for Spatiotemporal Composability* (Shi, Zhang, Cui; PKU / DeepSeek-AI, Aug 2026): https://arxiv.org/abs/2608.25512
- DeepSeek Harness source: https://github.com/deepseek-ai/deepseek-harness

The docs are in Chinese. Browser translate works well. The paper is 92 pages: read the abstract, intro and the examples section first.

## 7. Open questions
- [ ] Will the professor's package use deepseek-harness directly, or their own Cordis-based harness?
- [ ] Which plugins implement trace capture, verification and review in their framework?
- [ ] How does APM-managed content (skills/prompts) map onto Cordis plugins: one plugin per skill?
- [ ] Unread docs pages worth reading: scope subsystem, Service/Events API, tutorials 03–05, 07.
