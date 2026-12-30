# cpp-to-rust-skill

Open-source, generic agent skill repository for migrating C++ libraries to idiomatic Rust.

> **Nightly variant.** This branch targets projects that build with the nightly Rust compiler. For stable Rust, use the stable variant of this skill.

This repo contains the `cpp-to-rust-port` skill payload plus lightweight adapter files for common agent runtimes.

## Repository layout

```text
cpp-to-rust-skill/
├── AGENTS.md
├── CLAUDE.md
├── GEMINI.md
├── LICENSE
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── advanced-pattern-map.md      ← templates, RTTI, macros, move semantics, anti-patterns
    ├── build-system-integration.md  ← CMake+Cargo, Bazel+rules_rust, platform linking
    ├── concurrency-porting.md       ← atomics, async/await, thread pools, Send/Sync
    ├── cpp-rust-pattern-map.md      ← basic + advanced construct translation tables
    ├── cross-agent.md               ← cross-agent adapter design rules
    ├── ffi-and-unsafe-boundaries.md ← FFI safety, binding tool choice, ABI, panics and exceptions
    ├── nightly-toolchain.md         ← pinned nightly, feature gates, sanitizers, Miri
    ├── perf-and-parity.md           ← test gates, behavior differences, differential testing, sanitizers
    ├── performance-traps.md         ← cloning, iterators, enum bloat, FFI overhead, allocations
    ├── porting-playbook.md          ← phase-by-phase migration workflow
    └── sources.md                   ← 40+ tools, crates, case studies, and references
```

## Skill files

- `SKILL.md`: canonical operational instructions (covering scope, testing, build systems, idiomatic design, concurrency, FFI, anti-patterns, performance, and completion gates)
- `references/`: supporting migration guidance, pattern maps, and checklists
- `agents/openai.yaml`: optional metadata for skill catalogs that support it

## Cross-agent adapters

These files guide agents that edit this repository.

- `AGENTS.md`: generic shared agent guidance
- `CLAUDE.md`: Claude adapter (imports `AGENTS.md`)
- `GEMINI.md`: Gemini adapter (imports `AGENTS.md`)

## How to use

### Codex

```bash
mkdir -p ~/.codex/skills/cpp-to-rust-port
cp -R SKILL.md references agents ~/.codex/skills/cpp-to-rust-port/
```

Then invoke the skill with prompts like `Use $cpp-to-rust-port to migrate this C++ module to Rust.`

### Claude Code

Install for all your projects:

```bash
mkdir -p ~/.claude/skills/cpp-to-rust-port
cp -R SKILL.md references ~/.claude/skills/cpp-to-rust-port/
```

To share it with one project's team instead, copy the same files to `.claude/skills/cpp-to-rust-port/` in that repository. Claude loads the skill when a request matches its description, or you can run `/cpp-to-rust-port`.

### Gemini CLI

1. Copy `SKILL.md` and `references/` into the target project, for example under `docs/cpp-to-rust-port/`.
2. In the project's own `GEMINI.md`, add a line telling the agent to follow that `SKILL.md` for C++ to Rust work.

`AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` in this repository are for maintaining the skill itself. Do not copy them into target projects.

## Design goals

- Port only required scope first, then expand safely. Never big-bang rewrite.
- Prefer semantic, idiomatic Rust over mechanical translation.
- Preserve behavior and performance with measurable parity gates and differential testing.
- Keep `unsafe` and FFI boundaries explicit and minimal.
- Handle real-world concerns: build system integration, concurrency porting, performance traps, ABI compatibility, and dependency management.
- Learn from industry: guidance informed by Google Android, Cloudflare Pingora, Meta mobile, Mozilla Stylo, and ClickHouse migrations.

## Sources

Primary references are documented in [references/sources.md](./references/sources.md).
