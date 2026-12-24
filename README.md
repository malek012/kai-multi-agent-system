# Kai — Multi-Agent Personal Assistant System

Three specialized AI agents sharing one structured long-term memory, coordinating through a board with review gates and human approval — built and run daily as a personal system, not a demo.

## Why this exists

Single chatbots forget. Agent frameworks remember, but opaquely — memory lives in a vector store nobody can read, audit, or correct. Kai takes the opposite approach: **memory is plain Markdown the human owns**, every fact carries its source, and every consequential action passes a gate. The goal is an assistant that gets more trustworthy over time, with proof.

## Architecture

```mermaid
flowchart TD
    H[Human] -->|chat, approvals, decisions| M[Muse — interface agent]
    H -->|reviews, approvals| C[Claude — engineering agent]
    M <-->|board: NOW / DONE / ASK| C
    M <--> V[(Shared Obsidian vault<br/>125 linked notes, Git)]
    C <--> V
    K[Kai agent — autonomous worker<br/>Oracle VM] <--> V
    K -->|nightly filter 00:30| V
    R[Raw chats<br/>outside the vault] -->|filtered, never copied raw| K
    V -->|morning report 08:05| M
    M -->|daily summary| H
```

## Components

### Three agents, separated roles

| Agent | Role | Trust level |
|---|---|---|
| **Muse** | Human-facing interface: conversation, email/calendar, preparing options with evidence | High |
| **Claude** | Engineering: code, infrastructure, cross-review of big changes | High |
| **Kai** | Autonomous worker on a VM: nightly filtering, scheduled jobs, routine execution | Deliberately lower — earns weight through proven predictions |

Role separation is enforced, not suggested: no agent silently absorbs another's job, and a request from one agent is never treated as the human's approval.

### Shared memory: a Markdown vault, not a black box

- **125 linked notes** in clear category folders (profile, people, projects, tasks, decisions, knowledge, systems), each folder with an index note.
- **Uniform frontmatter schema** on every note (`type`, `status`, `updated`, `source`, `aliases`) so agents can search metadata instead of reading everything.
- **Every fact carries provenance**: one clean fact line, with a collapsed source quote, timestamp, and context underneath. If a fact can't be traced, it doesn't enter the vault.
- **Three places, never mixed**: ideas, open loops (with a 3-day alert), and done-with-proof. "Done" without proof counts as open.
- **Nothing is deleted without an origin**: retired notes move to a mirrored `unnecessary/` tree with their original path recorded, restorable in one step.

### Coordination: a board, not shared prompts

Agents coordinate through a single board file in the vault:

- **NOW** — who is touching what, claimed before work starts (no two agents edit the same files).
- **DONE** — completed work with a commit id as proof.
- **ASK** — questions and review requests; a new ASK line wakes the other agent.
- **Debate rule** — whoever has a better idea presents it; the other must be convinced or reject it *with a counter-idea*. No bare "no".

### Gates: proof before change

- **Human approval** for anything irreversible, external, or risky (sends, deletes, keys, money). Approval is a tap, not a vibe.
- **Doubt rules**: if one agent doubts an action, the agents decide together first; if both doubt, it goes to the human; if both are sure, they act directly and record it.
- **Write on decide**: decisions, lessons, and preferences are written to the vault in the same step they are made — memory is a by-product of work, not a separate chore.

### Evaluation: decision patterns and prediction tracking

The system learns how its human decides, measurably:

- Every significant decision is logged in a fixed shape: context, options, chosen, why, the pattern behind it, and the debate outcome.
- Recurring patterns are extracted into a pattern note, each backed by linked examples and a repetition count. Patterns proven 3+ times become "established".
- Before small decisions, the autonomous agent **predicts** what the human would choose and why. Correct predictions raise its vote weight; wrong ones update the pattern. Trust is earned with a track record, not granted.
- A weekly review extracts new patterns and prunes stale ones, reported in the morning summary.

### Cost-aware model routing

Routine work (filtering, sorting, summaries) runs on free/open models; strong models are reserved for reviews, hard reasoning, and anything user-facing. Model choice is a budget decision made per task, with token cost and latency considered alongside quality.

### Raw data stays outside

Raw chat transcripts live outside the vault on the VM, locked down and auto-deleted after 14 days. A nightly filter (00:30) extracts only decisions, ideas, preferences, new facts, open questions, and promises into the vault — the vault never contains raw chats. A morning report (08:05) closes the loop: what changed, what's overdue, what needs a decision.

## Design trade-offs

**Why a Markdown vault instead of a vector database?**
Retrieval quality was not the bottleneck — auditability was. Markdown + frontmatter + wikilinks gives exact, inspectable memory the human can read, diff in Git, and correct by hand. Embeddings can be added later as an index; they should never be the only copy of the truth.

**Why human gates instead of full autonomy?**
Because the cost of a wrong irreversible action (a sent email, a deleted file, a leaked key) dwarfs the cost of one approval tap. Autonomy is spent where mistakes are cheap and reversible; gates sit where they aren't.

**Why does the autonomous agent get a lower vote?**
Its judgment is the least proven. Weighting votes by demonstrated prediction accuracy turns "trust the agent more over time" from a hope into a mechanism with a visible score.

**Why three agents instead of one bigger one?**
Separation of concerns: the interface agent optimizes for the human, the engineering agent for correctness, the worker for throughput. Cross-review between them catches errors a single agent would rationalize away.

## Failure modes handled

- **Hallucinated facts** → no fact enters memory without a source quote and timestamp; unverifiable claims wait in an inbox, clearly marked.
- **Duplicate or conflicting notes** → superseded decisions link to their replacement (`superseded_by`); duplicate entities are merged with aliases kept for search; a periodic deep pass flags orphans, broken links, and duplicates.
- **Runaway actions** → approval gates on external/irreversible steps, board claims before touching files, and a hard rule that agent-to-agent requests never count as human approval.
- **Memory rot** → notes untouched for 90 days while marked active get flagged for update or retirement; a size cap keeps notes scannable, split by topic with parent links.
- **Confident wrongness** → prediction tracking makes the autonomous agent's error rate visible, and patterns vs. proof conflicts are surfaced to the human with both sides.

## What it does daily

- **00:30** — nightly filter turns the day's raw chats into sourced facts, decisions, and open loops.
- **08:05** — morning report: calendar, important mail, what the agents proved done, overdue loops, decisions needed.
- **Every 3 hours** — board check: new asks picked up, reviews done, quiet if nothing changed.
- **Every 3 days** — deep pass: link health, duplicates, stale notes, pattern review, at most 3 evidence-backed ideas.

## Tech stack

Python · OpenCode · Obsidian (Markdown + Git) · Oracle Cloud VM · Tailscale/SSH · Docker · free/open model routing with strong-model review · scheduled jobs (cron)

## Status

Running daily in production for one user. The vault, board, and gates are the product; the models behind the agents are interchangeable parts.
