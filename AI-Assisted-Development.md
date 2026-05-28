# AI-Assisted Development

This project is maintained collaboratively between Vijay and **Claude Code** (Anthropic's CLI for the Claude model). The collaboration has a deliberate shape — Claude is not just a code-completion assistant; it's a workflow partner with documented conventions about how to behave, what to read, when to ask questions, and how to commit work.

This page explains that shape so anyone (Claude or human) can step into the workflow without re-deriving it from scratch.

## The four-stage workflow

Most non-trivial work follows a four-stage pattern:

```
Brainstorm  →  Spec  →  Plan  →  Execute
```

### 1. Brainstorm

Vijay describes what he wants. Claude asks one clarifying question at a time, presents 2–3 alternative approaches with trade-offs, often surfaces visual mockups in a browser-based companion if the question is visual. The output is a set of locked-in decisions about what to build and why.

The brainstorming skill is documented in Claude's `superpowers:brainstorming` skill — but the operational version on this project is: *don't start writing code until the design is on paper and approved.*

### 2. Spec

Claude writes the locked-in decisions to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`. The spec is the **what** and **why**: what the change will accomplish, what's in scope, what's explicitly out of scope, why specific decisions were made over alternatives.

Vijay reviews the spec. If anything is wrong, Claude revises. The spec gets committed to git so the reasoning travels with the code.

### 3. Plan

Once the spec is approved, Claude writes an implementation plan to `docs/superpowers/plans/YYYY-MM-DD-<topic>.md`. The plan is the **how**: a sequence of bite-sized tasks (each ~2–5 minutes of work), with exact code, exact file paths, exact commands to verify each step, and exact commit messages.

The plan is structured so that any engineer (or any future Claude session) could pick it up and execute it without needing further context. No "TBD", no "add appropriate error handling," no hand-waving.

Vijay reviews the plan. Same revise-and-commit cycle as the spec.

### 4. Execute

Claude executes the plan one task at a time. After each task:

- The implementation is verified (grep checks, command output, visual preview).
- A commit is made with the planned message.
- Vijay reviews the commit before Claude proceeds to the next task.

If something surprising happens mid-task, Claude pauses and asks. The plan can be updated, but only with explicit confirmation.

For sufficiently independent tasks, Claude may dispatch subagents (`superpowers:subagent-driven-development`) — fresh agents per task with isolated context — and review their work in between. The redesign work on the sibling `awonderfullife` repo used this pattern.

## Where the documentation lives

Each repo carries five canonical docs files, plus this Wiki:

| File | Purpose | Updated when |
|---|---|---|
| `README.md` | Welcome mat for humans landing on GitHub | Project changes substantively |
| `CLAUDE.md` | Operator's manual for Claude sessions | Architecture or conventions evolve |
| `CHANGELOG.md` | Past — what shipped, in chronological order | Every meaningful change |
| `ROADMAP.md` | Future — planned work and deferred items | New deferred items emerge or land |
| `docs/superpowers/` | Specs and implementation plans (one per non-trivial project) | Per-project, when a brainstorm produces a spec |
| Wiki (this) | Long-form context, narrative, deep-dives | When the repo file would be too long or too off-topic |

The repo files are **canonical**. The Wiki is *commentary*. If they ever drift, the repo wins.

## The CLAUDE.md file

Every repo has a `CLAUDE.md` at its root. It's intentionally written *for Claude*, not for humans — though humans benefit from reading it too. It captures:

- What the project is (one paragraph).
- Build, run, deploy mechanics (exact commands).
- The architectural patterns that aren't obvious from the file structure.
- Maintenance gotchas (like the triplicate-translation reality on this site).
- Project documentation conventions (where specs and plans live).

When a new Claude session starts, the first thing it should do — and the first thing the system makes it do — is read this file. Without it, Claude would derive the wrong assumptions from the file structure alone.

## The memory system

Claude Code maintains a per-workspace memory directory that persists across sessions. For this workspace (`/home/vpanangipally/workshop/`), the memory holds:

- **`user_blog.md`** — facts about Vijay's personal blog project (the sibling repo).
- **`feedback_aesthetic.md`** — Vijay's aesthetic preferences (humanist sans / Manrope, crispness over decoration, photography over illustration). Relevant when proposing design changes.
- **`project_blog_followups.md`** — deferred items on the personal blog.
- **`project_ezziclarity.md`** — facts about this project: it's separate from Vijay's work at Exchange Solutions, deployed on Cloudflare Pages, has the WordPress provenance, has the email-migration follow-up, has the GitHub About panel filled in.

A future Claude session starts by reading these. They prevent re-asking "what's this project about?" or "do you want Manrope or a serif?" — questions Vijay has already answered.

## When to use Claude vs. just do it yourself

Claude is genuinely useful for:

- **Multi-file coordinated edits** (e.g., updating the same nav across 15 HTML files).
- **Translation work** when you want consistent voice across EN/FR/AR.
- **Design exploration** with the visual companion (browser-based mockups).
- **Diagnosis** (the 522 on `www.ezziclarity.ca`, the WordPress remnants in CSS — both surfaced via systematic auditing Claude is good at).
- **Documentation** (this Wiki, the changelog, the roadmap — drafted by Claude, refined by Vijay).
- **Infrastructure walkthroughs** (the step-by-step Cloudflare dashboard guidance for custom domains and DNS).

Claude is less useful for:

- **Tiny one-off edits** (changing a single typo is faster done directly).
- **Visual judgment calls** that can't be expressed as mockups (final font tweaks, image cropping).
- **Domain decisions** that require Vijay's authority (what the business actually does, who Arva targets, etc.).

The right default: **start with Claude for any change touching more than one file, and shift to direct editing for trivial in-file changes.**

## Practical conventions on this repo

A few specifics that emerged through working on the project:

- **Commits are atomic and descriptive.** Each commit has a clear subject (50 chars or less, imperative voice) and a body explaining *why* in 2–4 sentences. Co-authored by Claude when Claude was the implementer.
- **No `--no-verify`.** Pre-commit hooks (when added) get respected.
- **Push to `main` directly** for low-risk personal-project changes. No PR overhead. The CHANGELOG and ROADMAP carry the review/visibility burden that a PR would.
- **Verify deploys.** After every push, hit the live URL and confirm the change rendered. Or curl it.
- **Talk through the why in the commit message, not the diff.** The diff shows *what* changed; the message should say *why*.

## A note for future Claude sessions

If you're reading this in a future session: welcome. The repo is in good shape. Your typical workflow:

1. Read `CLAUDE.md` (you should have been pointed there already).
2. Skim `CHANGELOG.md` to see recent history.
3. Skim `ROADMAP.md` to see what's pending.
4. Check workspace memory (`~/.claude/projects/-home-vpanangipally-workshop/memory/MEMORY.md` index) for project context.
5. If Vijay's request is non-trivial, propose a brainstorm → spec → plan workflow before touching code.
6. Commit often, descriptively. Push when Vijay confirms.

The system is designed for you. Don't fight it.
