# APM: Agent Package Manager (Microsoft)

> Back to [plan.md](plan.md)

## 1. What it is
APM is Microsoft's open-source **dependency manager for agent configuration**: skills, instructions, prompts, agents, hooks, MCP servers and plugins. Think `package.json` + lockfile, but for what an AI agent loads. You declare dependencies in `apm.yml`, `apm install` resolves them from git, pins exact commits plus SHA-256 hashes in `apm.lock.yaml`, and writes the files in the format each harness expects (Claude Code, Copilot, Cursor, Codex, Gemini, **pi**, **hermes**, …). It installs files and exits. It does not run the agent.

**How the professor described it** in the intro call: *"APM, Agent Package Manager, for the self-evolution versioning."* They confirmed it's Microsoft's and said: *"we haven't modified it yet… right now we're just using it with Band-Aids on top."*

## 2. Role in a self-evolving harness
**Layer: versioning / distribution of evolvable artifacts.** When the harness evolves a skill or prompt, APM + git give you:
- a **versioned, pinned** record of exactly which skills/prompts each harness version loads
- **rollback**: re-pin to an earlier tag
- **drift detection** (`apm audit`): flags files changed outside the source of truth
- portability: the same evolved skills deploy to several harnesses

## 3. Key concepts
| Term | Meaning |
|---|---|
| **Primitive** | Skills (`SKILL.md` folders), instructions, prompts, agents, hooks, commands, MCP servers, LSP servers, plugins |
| **`apm.yml`** | Manifest: name, version, targets, dependencies (`apm`, `mcp`, `lsp`), scripts |
| **`apm.lock.yaml`** | Resolved commits + file hashes + transitive deps. Commit it. |
| **`.apm/`** | Your package's own authored primitives (the source) |
| **Targets** | Harnesses to deploy to: `claude`, `copilot`, `cursor`, `codex`, `gemini`, `opencode`, `pi`, `hermes`, … |
| **Deployed files** | `.claude/`, `.github/`, `.agents/`, `CLAUDE.md`, … These are **build output**: don't hand-edit them. |
| **Policy** | `apm-policy.yml` in an org's `.github` repo restricts allowed sources |

## 4. How it works
```
apm.yml ──apm install──> resolve git refs ──> apm.lock.yaml (pins + hashes)
                                         └──> write per-target files (.claude/skills/…, AGENTS.md, …)
.apm/ (your source) ──apm compile──> aggregate root files (CLAUDE.md, AGENTS.md, GEMINI.md)
```
Package layout:
```
my-agent/
  apm.yml
  apm.lock.yaml
  .apm/
    skills/<name>/SKILL.md        # name field must match folder
    instructions/*.instructions.md
    prompts/*.prompt.md
    agents/*.agent.md
    hooks/*.json
```
**A release is a git tag.** `git tag -a v1.0.0`, with `version:` in `apm.yml` kept equal to it. Consumers pin `owner/repo#v1.0.0`.

### Using it for self-evolution (my take)
- The evolver should edit **`.apm/` sources**, then run `apm install` / `apm compile`. It should never edit deployed `.claude/...` copies, or `apm audit` reports drift and `--frozen` fails.
- Each accepted evolution = commit + tag (`evo-3`), which is similar to A-Evolve's git-tag gating ([A-Evolve.md](A-Evolve.md)).
- Shared, reusable skills can be split into separate packages and pinned by tag. Bumping a pin = adopting an evolved skill.

## 5. Quickstart / reference
```bash
brew install apm                  # or: pip install apm-cli   (Python 3.11+)
                                  # or: curl -sSL https://aka.ms/apm-unix | sh
apm init -y                       # create apm.yml
apm install owner/repo#v1.0.0     # add a dependency
apm install owner/repo --skill name
apm install --frozen              # CI: lockfile only, fail on mismatch
apm update                        # move pins forward deliberately
apm compile                       # generate CLAUDE.md / AGENTS.md
apm run [script]                  # run a scripts: entry
apm audit [--ci]                  # drift + hidden-unicode check
apm view owner/repo versions      # list tags
apm find <file>                   # which package wrote this file
apm deps why <pkg>
apm export-patch                  # turn a hand edit into a patch
```
Minimal `apm.yml` (verbatim from docs):
```yaml
name: payments-api
version: 1.0.0
targets: [copilot, claude]
dependencies:
  apm:
    - contoso/review-skills#v1.1.0
  mcp:
    - io.github.github/github-mcp-server
```
Setting `targets:` makes output deterministic. Omitted, targets are auto-detected per machine.

## 6. Links
- Repo: https://github.com/microsoft/apm (Apache-2.0)
- Docs home: https://microsoft.github.io/apm/
- How APM works: https://microsoft.github.io/apm/concepts/how-apm-works/
- Manifest schema: https://microsoft.github.io/apm/reference/manifest-schema/
- Create a package: https://microsoft.github.io/apm/producer/create-a-package/
- Still to read: lockfile spec, targets matrix, update-and-refresh, write-primitives, release-a-version (all linked from the docs nav)

## 7. Open questions
- [ ] What "Band-Aids" did the professor add? Which APM behaviours get in the way of self-evolution?
- [ ] Is the harness's own evolving state versioned through APM packages, or only through git tags?
- [ ] Does their framework call `apm` after each evolution cycle, or only for releases?
