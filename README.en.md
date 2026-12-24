# Weave (一语织物) · Layered Software Engineering Discipline

> Speak once, eight roles weave the delivery.

[![MIT License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Pure Markdown](https://img.shields.io/badge/skill-pure%20Markdown-blue.svg)](#installation)
[![Agent Agnostic](https://img.shields.io/badge/agent-agnostic-orange.svg)](#installation)
[![Trigger: 开始工程](https://img.shields.io/badge/trigger-%E5%BC%80%E5%A7%8B%E5%B7%A5%E7%A8%8B-purple.svg)](#how-to-trigger)

> Language: [中文](./README.md) · [English](./README.en.md)

A general-purpose agent skill that makes code engineering **disciplined, verifiable, and cumulative**. No implementation code before requirements are confirmed; no work before the design is confirmed; no review before checks pass. Every step is backed by real commands and output, and the project's rules and decisions accumulate in `.project_memory/` across sessions.

**Not tied to any agent software**: pure Markdown, no code, no build, no private API — any agent that can load a skill directory can use it.

## What it solves

- Writing code before requirements are clear, then finding the direction was wrong halfway through
- Saying "should be fine" with no real commands or output to back it up
- Project conventions scattered across chats, lost on the next session
- One heavyweight process for tiny tasks, one too loose for large ones

## Installation

Put the whole directory where your agent loads skills from, then restart the session (or reload skills).

| Agent | Common skills directory |
|---|---|
| Claude Code | `~/.claude/skills/` or the project's `.claude/skills/` |
| Cline / Roo Code | the project's custom instruction directory (e.g. `.clinerules/`) |
| Other skill-capable agents | that software's skills / instructions directory |

```bash
git clone https://github.com/zycskylove520/weave.git
# copy the whole weave/ directory into your agent's skills directory
```

> The entry is `SKILL.md` with YAML frontmatter; if your agent uses another entry convention, just point it at the entry file — no content changes needed.

## How to trigger

Say **"开始工程"** (the exact four Chinese characters); it also auto-loads during day-to-day coding, bug fixing, debugging, refactoring, and code review per its description.

The first step after triggering is **one question to you**: whether to build in `<the current session directory>`. The default candidate is the current session directory (not the agent software's own runtime directory); work starts only after you confirm or name a different path, so the project never lands in the wrong place.

## Three usage scenarios

### 1. First use (empty project)

Tell the agent "开始工程" and what you want to build. It first **discusses architecture, language, naming, and stack with you** — never decides for you — persists the conventions as project rules, then enters requirements clarification. You just answer its questions and make the key calls.

### 2. Joining an existing project

- **Code exists, no memory yet**: it reads the source in batches and decides the document layout itself (organized by "how you'll look it up when writing code", nestable), distilling reusable writing conventions — each with path evidence, rules not inventories. It flags questionable designs, negotiates with you, then builds `.project_memory/`. No unasked rewrites.
- **Code and memory both present**: it reads `INDEX.md` and the conventions first, works within existing conventions, and doesn't rewrite your rules. **Before writing business/core code it retrieves the relevant conventions and follows the existing style**; new patterns are written back only after real verification.
- **Don't want the full process**: small changes can trim the flow, but "no code before requirements are clear" never changes.

### 3. Next time

No need to re-explain the project. Say "开始工程" plus the new requirement — it reads the existing memory and picks up where the conventions left off. When long-term conventions change during delivery, they're written back to the rules layer and apply automatically next time.

## How it works (overview)

Complex tasks advance through **two tiers, eight roles**: **Front Desk (Role 0, talks to you) → Back Office (Controller + six execution roles)**; the Controller is Role 1, managing the six execution roles, holding gate authority, and acting as sole memory writer, each with a clear job:

| Role | What it does for you | What you get when it's done | Who decides |
|---|---|---|---|
| 0 · Front Desk | Understands requests, confirms the project root, hands work to Controller, relays evidence-backed results; stays available to chat | A self-contained handoff to Controller and a one-line progress/result; no engineering artifacts or memory files | None — Controller decides |
| 1 · Controller (dispatch / decide / memory) | Manages the six execution roles, decides G1/G2/go-no-go on your behalf, updates project memory after collecting all reports, reports to Front Desk | Handoffs, recorded decisions, up-to-date memory directory, report to Front Desk | **Controller decides fully on your behalf**, with recorded evidence |
| Product | Turns your vague idea into clear requirements with acceptance criteria | A requirements doc (goals / user stories / priorities) | **Controller**: decides acceptance criteria |
| Architect | Designs the initial structure from the confirmed requirements, picks language and stack | Architecture decisions + interface contract | **Controller**: decides tech choices |
| Developer | Writes code in small, compilable steps against a plan | Working code + execution plan | Agent self-check |
| Tester | Writes tests, probes edge cases, pastes real command output | Test report + verifiable run evidence | Agent self-check |
| Reviewer | Reviews the diff and evidence, finds issues and fixes | Review verdict + issue list | Agent self-audit; Controller if disputed |
| Ops | Prepares release material and a rollback plan | Release checklist + rollback plan + watch items | **Controller**: decides go/no-go only after all pre-deploy checks pass |

Front Desk is a persistent front desk available to chat; Controller manages Roles 2–7, which run in **strict artifact-dependency order**: a downstream role starts only after the upstream handoff is on disk; conditional parallelism happens only inside one role when its units own non-overlapping files. A defect in an upstream artifact freezes downstream and returns that artifact for revision, so errors don't propagate.

**Three routine decision points** (bolded in the table) — acceptance criteria, tech choices, and go/no-go when deployment is involved — are **decided fully by Controller on your behalf, with recorded evidence**; there is also a conditional one — Controller settles review disputes. The agent drives the rest by discipline.

**If your agent software has no multi-agent support**: **the Front Desk role is dropped**. A single agent acts as Controller with full authority, plays the six execution roles in order, and decides gates and updates memory itself, writing each intermediate artifact to a file for the next phase. Ordering, gates, verification, and memory accumulation of the six execution roles all stay the same — you just lose delegation-based parallelism and chat decoupling. This is not a degraded mode; it's the single-threaded form of the same discipline.

**If subagents or multi-agent collaboration are available**: capability detection makes the main agent play **Role 0 only (Front Desk)** — it understands requests, hands them to Controller, and relays evidence-backed results. It does no engineering work itself (no reading/editing source, no writing handoff artifacts or project memory, no commands or verification), ends its turn right after handing work off, and stays available to talk at any time. If you change a request or ask for progress mid-task, Front Desk replies immediately with a short line and asks Controller asynchronously, without blocking. Controller manages Roles 2–7, decides gates with recorded evidence, and **updates the engineering memory directory before reporting to Front Desk**. Gates, TDD red-first, and verification evidence are unchanged, carried out by the executing agent and an independent verifier; nobody claims completion from self-reports. Inspired by `@kadaliao/dsh-bots`' "dispatcher only dispatches" and two-tier team leads. If delegation tools exist but policy disallows them, or no executor is available, Front Desk is dropped and Controller takes over, falling back to the single-threaded flow above. Within branch 2, an **asynchrony check** (read the delegation tool's own description: does the call return immediately and deliver results/questions/blockers as a new waking message?) selects **async mode** (end turn after handoff, stay available to chat) or **synchronous delegation fallback** (reply "handed to Controller", wait synchronously, then relay once; no false promise of async chat, per P0 #8 honesty). Both hard constraints — Front Desk only hands to Controller, Controller holds gate authority and is sole memory writer — hold in either mode.

**Two hard constraints (P0 #12/#13)**: ① **After every completed task, update the engineering memory directory so it stays current** — **Controller is the sole writer**, doing this before reporting to Front Desk: at minimum refresh `status.md`, check `INDEX.md` pointers, write norm/decision changes into the responsibility directories, and record issues in `open-questions.md`; no norm change does not mean skipping the update. ② **Whenever delegation is supported, the main agent only hands the work to Controller and stays available to talk to you**, doing no engineering work itself; Front Desk is dropped and Controller takes over only when delegation is genuinely unavailable (or you explicitly ask it to work directly). Small or "too simple" tasks are not a reason to bypass either constraint.

This is **discipline and verifiability, not a system-enforced hook**: it makes violations and unverified claims visible and checkable, but cannot physically stop an agent from bypassing the flow.

Full runtime rules and engineering memory: `SKILL.md`. Per-role projections: `roles/` (one file per role, all eight). Six execution roles' detail: `workflows/multi-agent-feature.md`. Front Desk → Controller two-tier protocol and handoff contract: `workflows/cto-Controller-mode.md`.

## When to use it

**Good fit:**
- Code-engineering work with real scale or multi-person / multi-agent collaboration: new features, refactors, cross-module changes.
- Long-lived projects where rules and decisions must accumulate across sessions instead of getting lost in chat.
- Work that needs an auditable process: when and on what evidence Controller decided requirements, stack, and go/no-go, and whether claims have real output behind them.
- Cases where quality and process discipline matter more than "fastest possible output": production code, open source, team projects.
- Agents with subagent support make the main agent Role 0 (Front Desk) that only hands work to Controller and stays available to chat, while Controller manages Roles 2–7 carried out by subagents / other agents; without it, Front Desk is dropped and Controller plays all roles single-threaded (see "How it works").

**Poor fit / trim as needed:**
- Pure chat, research, or documentation tasks — non-code work doesn't trigger this skill.
- One-shot tiny edits (typo, constant tweak): skip the full handoff set, trim to the minimum.
- Strongly sequential tightly coupled work (e.g. TDD red→green→refactor): hand it to one executing agent to do sequentially, with no forced parallelism; when delegation is supported, Front Desk still only hands it to Controller (P0 #12).
- Expecting system-level enforcement: this is discipline, not a hook — it cannot physically stop an agent from bypassing the flow.

## Directory structure

```
weave/
├── SKILL.md              # thin entry: navigation, red lines, engineering memory
├── README.md / README.en.md
├── roles/                # per-role projections (not a new normative layer; gates/P0 stay in SKILL.md and core/)
│   ├── front-desk.md            # Role 0 Front Desk (front desk, branch 2 only)
│   ├── controller.md         # Role 1 Controller (dispatch / decide / sole memory writer)
│   ├── product.md / architect.md / developer.md
│   └── tester.md / reviewer.md / ops.md
├── core/                 # general rules; includes memory/ engineering-memory capability cluster
│   └── memory/           # content model / document tree / retrieval-and-writeback (filename = capability)
├── workflows/            # init-project-memory / feature / bugfix / refactor / multi-agent…
├── languages/            # language rules — read the relevant one before coding
├── topics/               # cross-cutting: security / performance / concurrency / API design…
└── CHANGELOG.md / LICENSE
```

**Convention-based directories**: each layer's INDEX only declares a read protocol — "the filename is the applicability signal" — instead of registering files. Adding a workflow, capability, language, or topic only creates a new file; **no index changes**.

## License

[MIT](./LICENSE)
