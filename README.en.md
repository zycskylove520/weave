# Weave (一语织物) · Layered Software Engineering Discipline

[中文](./README.md) | English

![Pure Markdown](https://img.shields.io/badge/format-Pure%20Markdown-4db6ac?style=flat-square)
![Agent Agnostic](https://img.shields.io/badge/runtime-agent%20agnostic-f59e0b?style=flat-square)
![Architecture](https://img.shields.io/badge/model-Two--tier%20Eight%20Roles-2c547e?style=flat-square)
![Trigger](https://img.shields.io/badge/trigger-%E5%BC%80%E5%A7%8B%E5%B7%A5%E7%A8%8B-8b5cf6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

> **Speak once, eight roles weave the delivery.**

Weave is a **pure-Markdown, agent-agnostic** skill for code engineering that makes the process **disciplined, verifiable, and cumulative**. No implementation code before requirements are confirmed; no work before the design is confirmed; no review before checks pass. Every step is backed by real commands and output, and the project's rules and decisions accumulate in `.project_memory/` across sessions.

Pure Markdown — no code, no build, no private API. Any agent that can load a skill directory can adopt it directly.

---

## Why Weave

The hard part of delegating engineering work to an agent is rarely typing speed — it is that **conversation, execution and judgment are collapsed into one mind**:

| Common problem | Consequence |
|---|---|
| Writing code before requirements are clear | Weeks of work undone by a misunderstood goal |
| "Should be fine" with no proof | No real command or output to judge whether to trust it |
| Project conventions live in chat history | Every new session starts from zero; style drifts |
| One agent carries the whole task | No role separation, no independent review |
| One rigid process for every task | Small edits feel heavy while big changes still miss gates |

Weave separates **conversation from execution**, breaks execution into a **handoff-driven role chain with gates**, and **persists conventions as project memory**. The name says it all: **one word** is the front desk taking your request, **weaving** is eight roles working in order, and **the fabric** is the delivered work plus lasting memory.

## Architecture

```mermaid
flowchart TB
    You["You · 「开始工程」 or a code task"] --> Branch{"Capability check<br/>delegation available?"}

    Branch -->|"No"| Single["Branch 1 · Front Desk removed<br/>Controller takes over, plays six roles in order"]
    Branch -->|"Yes"| FD

    subgraph Front["Role 0 · Front Desk (always conversational)"]
        FD["Takes the request · confirms project root<br/>Relays evidenced results · asks via cards when needed"]
    end

    subgraph Back["Backend · Controller coordinating six roles"]
        CT["Role 1 · Controller<br/>Dispatches · decides at gates · sole memory writer"]
        subgraph Roles["Six execution roles · ordered by handoff dependencies"]
            P["Product"] --> A["Architect"] --> D["Developer"] --> T["Tester"] --> R["Reviewer"] --> O["Ops"]
        end
        G1{{"G1 · Acceptance"}}
        G2{{"G2 · Design"}}
        G3{{"G3 · Verification"}}
        CT --> P
        O --> CT
        P -.-> G1
        A -.-> G2
        T -.-> G3
        CT -. decides with basis .-> G1
        CT -. decides with basis .-> G2
    end

    FD -->|delegates| CT
    CT -->|evidenced results| FD
    FD --> You
    Single --> CT

    CT --> MEM[("Project Memory<br/>conventions · decisions · history")]
    MEM -. "reused next session" .-> FD
```

## Core strengths

### Four progressive layers, thin entrance

`SKILL.md` stays resident with navigation and red lines; detailed rules are read on demand through four layers: **L1 General rules** (`core/`), **L2 Orchestration workflows** (`workflows/`), **L3 Language guides** (`languages/`), **L4 Cross-cutting topics** (`topics/`). Every INDEX uses a **convention-based** protocol — the filename is the applicability signal, so adding a workflow, capability, language or topic means creating a file, **not editing any index**.

### Two tiers, eight roles — conversation stays separate

Role 0 (Front Desk) is your only direct interlocutor: it understands intent, confirms the project root and relays evidenced conclusions. Role 1 (Controller) manages the six execution roles, decides at gates and is the sole memory writer. Product → Architect → Developer → Tester → Reviewer → Ops advance in strict handoff order, with conditional parallelism only for independent units whose file ownership does not overlap.

### Capability routing, one discipline in two forms

- **Delegation available**: the main agent plays only Role 0, handing work to the Controller and staying conversational; depending on the delegation tool's async criteria it runs in either async form or synchronous degraded form, without claiming capabilities the host lacks.
- **No delegation**: the Front Desk is removed and the same agent acts as Controller, playing all six roles in order and writing intermediate artifacts to files. Gates, handoffs, verification and memory persist unchanged — this is the single-threaded form of the same discipline, not a downgrade.

### Controller-led decisions and three gates

G1 acceptance criteria, G2 technical choices and release go / no-go are decided **on your behalf by the Controller with the basis recorded** in PRD / ADR / release notes — never asserted verbally; disputes in review are also settled by the Controller. Gates advance G1 → G2 → G3 in order with no back-filling, and a defective upstream handoff freezes downstream work.

### Handoff-driven, bidirectional hard gates

Every stage has both **entry criteria** and **exit criteria**, and handoffs must be written as structured files for the next stage to read. Tailoring applies to *which* artifacts a small change needs, **never to skipping an unmet entry condition** — even a small task cannot start writing code before requirements are clear.

### Project memory with content quality

`.project_memory/` comprises 6 duty directories, 3 root files and `tmp/`. Each entry uses a five-part form (stable ID + kind + statement + evidence + date and fact level) and favors reusable recipes ("copy which file → change where → how to verify") over lists that go stale. The document tree and coverage map live in `.project_memory/tmp/PLAN.md`; rules are recalled before coding and written back only after validation.

### TDD red light and evidence chain

Production code for new logic or bug fixes requires a failing test that genuinely fails, with its red-light record, before implementation; behavior-preserving refactoring confirms a green baseline, keeps every step green and compares the full suite against baseline. Every change leaves real commands and output summaries, and close-out runs a binary gate-compliance check (GATE-LOG coverage, basis pointers, block closure, and the close-out triad) before anything is called done.

### Front Desk asks, backend delegates questions

The Front Desk may show blocking question cards when needed to clarify intent and relays structured `question` items on behalf of the backend; backend roles (Controller + six execution roles) never ask the user directly or show question cards, submitting structured questions to the Front Desk instead. This is the sole legitimate user-question channel; the Front Desk does not show stage-gate confirmation cards (gates are decided by the Controller).

## Install

Drop the whole directory into your agent's skill directory and restart the session (or trigger a skill reload).

```bash
git clone https://github.com/zycskylove520/weave.git
# copy the whole weave/ directory into your agent's skills directory
```

| Agent | Typical skills directory |
|---|---|
| Claude Code | `~/.claude/skills/` or project `.claude/skills/` |
| Cline / Roo Code | Project custom instruction directory (e.g. `.clinerules/`) |
| Other skill-capable agents | That tool's skills / instructions directory |

> The entry point is `SKILL.md` with YAML frontmatter; if your agent uses a different entry convention, simply point it at that file — no content changes needed.

## How to trigger & use

Say **「开始工程」** (the exact four Chinese characters); it also loads by description for everyday coding, bug fixing, debugging, refactoring and code review.

The first step **confirms the project root**: the default candidate is the current session directory (never the agent software's own runtime directory). Work starts only after you confirm or provide another path, so the project is never created in the wrong place. Then it routes by directory state:

| Scenario | What happens |
|---|---|
| **Fresh project** | Discusses architecture, language, naming and stack with you before writing conventions into project files, then enters requirements clarification — never deciding silently on your behalf |
| **Code exists, no memory yet** | Reads the source in batches, records reusable writing conventions with path evidence, flags questionable designs for discussion, and builds `.project_memory/` without unauthorized rewrites |
| **Code and memory both exist** | Reads `INDEX.md` and follows existing conventions, recalls relevant rules before writing core code, and writes back new patterns only after validation |
| **Next session** | No need to repeat the background — say 「开始工程」 + the new request; it picks up from existing memory |

If you do not want the full process, small changes can be tailored — but **"no code before requirements are clear" never changes**.

## Good fit / not a fit

**Good fit**

- Non-trivial code projects with multi-person or multi-agent collaboration: new features, refactors, cross-module changes
- Long-lived projects whose conventions and decisions must accumulate across sessions
- Work that needs an auditable process: when and on what basis the Controller decided requirements / design / go-no-go, and whether assertions have real output
- Quality-over-speed work: production code, open-source projects, team projects
- Agents with subagent support (front desk stays conversational) or without it (Controller plays all six roles in order)

**Not a fit / tailor as needed**

- Casual chat, research, documents or other non-code tasks: the skill does not trigger
- One-off tiny edits (typos, constants): skip the full handoff set and tailor to the minimum
- Tightly coupled sequential work (e.g. TDD red → green → refactor): let one execution agent finish sequentially, no forced parallelism
- Expecting system-level hard interception: this is discipline, not a hook — it makes violations and unverified claims visible and checkable rather than physically blocking them

## Directory layout

```
weave/
├── SKILL.md              # Thin entrance: navigation, red lines, project memory
├── README.md / README.en.md
├── roles/                # Per-role projections (no new rule layer; gates and P0 live in SKILL.md/core)
│   ├── front-desk.md            # Role 0 Front Desk (Branch 2 only)
│   ├── controller.md            # Role 1 Controller (dispatch / decisions / sole memory writer)
│   ├── product.md / architect.md / developer.md
│   └── tester.md / reviewer.md / ops.md
├── core/                 # General rules: requirements, design, coding…; memory/ capability cluster
│   └── memory/           # Content model / document tree / retrieval loop (filename is the capability)
├── workflows/            # Orchestration: initial memory build / feature / bugfix / refactor / multi-agent…
├── languages/            # Language guides: read the matching one before coding
├── topics/               # Cross-cutting topics: security / performance / concurrency / API design…
└── CHANGELOG.md / LICENSE
```

## FAQ

**How does this relate to the DSH plugin?**
This repository is the runtime-agnostic specification — pure Markdown, no runtime binding. [dsh-weave](https://github.com/zycskylove520/dsh-weave) is its DeepSeek Harness specialization, adding Weave mode, tools and the Loom panel.

**Can I use it if my agent has no subagents?**
Yes. The Front Desk is removed and the Controller takes over, playing all six roles in order — gates, handoffs, verification evidence and project memory remain intact.

**Why "evidence before assertion"?**
Because "should be fine" cannot be reviewed. Every check leaves a real command and output summary so completion can be judged rather than trusted blindly.

**Does it enforce rules at the system level?**
No. It is a discipline and verifiability specification, not a system hook; it makes violations and unverified claims conspicuous rather than physically preventing circumvention.

## License

[MIT](./LICENSE)
