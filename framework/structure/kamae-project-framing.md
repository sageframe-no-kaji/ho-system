---
id: "2.1"
title: "Kamae: Project Framing"
type: structure
stage: n/a
status: stable
tags: [ho-system, kamae, project-planning, framing]
---

# Kamae (構え): Project Framing

## The Pre-Ho Phase: From Idea to Buildable Plan

---

## 1. What Kamae Is

In martial arts, **kamae (構え)** is the ready stance — how you position yourself before engaging. You're not fighting yet, but you're oriented correctly. Feet set, weight balanced, awareness open. You don't rush in; you set your stance first.

In the Ho System, kamae is getting — and staying — in stance for the build. Most of its work happens before the first ho: it takes a project from its earliest articulation — the core idea, the problem it addresses, the research that grounds it — and produces a structured plan that hos can be written from. Without it, the first ho is guessing at scope, the second ho discovers the architecture was wrong, and the third ho gets thrown out entirely. But the stance is kept, not just taken: two of the chain's links are written at build time — the per-ho documents (§2.5) that take the stance for each session, and the State Memory (§2.7) that recovers it after every context wipe. In martial arts too, kamae is not only the stance you open from; it is the stance you return to between exchanges.

Kamae begins with ideation, not after it. The discipline of understanding a problem space before proposing to build in it — what the Ho System calls [[ho-seed-template#Precedential Thinking|precedential thinking]] — is the first act of project framing, not a prerequisite to it. The [[ho-seed-template|Project Seed]] (framework/templates/ho-seed-template.md) captures the output of that thinking and becomes the evaluative foundation against which all downstream decisions are judged.

The Kanyō pilot did this implicitly — the Ho-00 overview document was a single artifact that combined brainstorming, architecture, tool selection, and ho sequencing into one 350-line document. It worked, but it conflated concerns that serve different purposes and that change at different rates. Separating them makes the process repeatable and the outputs more useful.

Project Framing produces four framing documents, in order. Each builds on the previous one and increases the level of commitment:

```
Seed → System Design → README → Ho Overview
(K1)    (K2)            (K3)     (K4)
```

When the Ho Overview is complete, you have enough to write individual hos from the [[shu-ho-template|shu-stage template]] (framework/templates/shu-ho-template.md) or whichever template is appropriate for the learner's level. Those per-ho documents are the fifth link in the chain — the **Kamae 5** documents (§2.5), written one per ho at build time rather than during the framing phase. A sixth link joins them at build time: the **State Memory** (§2.7 — **Kamae 6**), the project's living cross-session memory, written continuously as the build runs and read first by every returning session. Four framing documents; six links.

All six are Kamae documents on the **same footing** — equally first-class, equally findable. They split by *role*, not rank: **K1–K4 are preparation** — the up-front framing ladder (opinions → decisions → scope → sequence), written once; **K5 and K6 are action-time** — K5 the *pre-action* document that takes the stance for each session, K6 the *record of action* that keeps the whole build's place across the context wipes between sessions. Commitment is a matter of scale: the project-scale ladder runs K1–K4; K5 commits at session scale — one ho's worth of bounded intent; K6 commits nothing — it records. (In an autonomous build K6 is the single most-read document of all — a peer, if anything primary, never lesser.)

**Kamae sits at project scope.** It frames *the specific thing being built*. This is distinct from **practitioner scope** — *how the practitioner works*, regardless of project: the operating discipline (how testing, linting, permissions, and verification are handled), the environment configuration (IDE settings, agent instructions such as `CLAUDE.md`), and the practitioner's profile (stage, language preferences, tool stack). Practitioner scope is established once per practitioner-tool combination and travels across projects; Kamae is done once per project. The two meet at ho-00, where the project's specific instantiation of the operating discipline gets encoded in the repo. For the practitioner-scope canonical document, see [[operating-discipline|The Operating Discipline]] (practitioner/operating-discipline.md).

---

## 2. The Kamae Documents

### 2.1 The Project Seed

**What it is:** The core idea of the project — the philosophical foundation from which everything else follows. The seed captures the problem, the landscape of what exists, the vision, the audience, the constraints, an initial architectural opinion, and honest self-assessment of what the builder knows and wants to learn. It is the product of precedential thinking: research, reflection, and genuine engagement with the problem space.

**What it's NOT:** A brainstorming dump. The seed is structured enough that someone else — a collaborator, an AI, a future version of yourself — can read it and understand what you're trying to build and why. Enthusiasm is welcome. Messiness is fine in places. But the seed should reflect understanding of the territory, not just excitement about the destination.

**What "done" looks like:**

Someone reading this document should understand:

- What the problem is and why it persists (not just that it exists)
- What exists in the space and where the genuine gap lives
- What the project does, in plain language
- Who it's for
- The builder's initial architectural thinking (opinions, not specifications)
- What constraints reality imposes (hardware, budget, time, skills)
- What the builder already knows and what's genuinely new territory

**What "done" does NOT look like:**

- Committed technology choices (those are finalized in System Design)
- File structures or code architecture (too early)
- Concrete scope (that's the README)
- A polished narrative (this is working material)

**The seed's evaluative role:** The seed is not a document you write once and file away. It is the reference point against which all downstream decisions are judged. When something isn't working three hos in, you go back to the seed and ask: is the core idea still right? If yes, the problem is downstream. If no, you change the seed — deliberately, with eyes open, with a note about what changed and why. The revised seed becomes the new evaluative foundation.

In architecture, this is the _parti_ — the core organizational idea that every design decision is evaluated against. The seed is the parti of the project.

**Relationship to what comes next:** The seed is the input to the System Design. It has opinions about architecture; the System Design turns those opinions into decisions. It has a vision of what the project accomplishes; the README turns that vision into concrete scope.

**Example from Kanyō:** The origin story (conversation with Claudia Goldin on a flight), the vision (automated falcon timeline), the motivating enthusiasm, the landscape research into existing wildlife monitoring tools. In the Kanyō pilot this was never written as a standalone document — the seed was internalized by the builder, whose background in systems architecture and design meant the precedential thinking happened naturally. The framework makes this phase explicit so it can be taught and facilitated.

**Example from Hōzō:** The seed document that described the pain point (home-lab users want off-site ZFS backups without a second NAS), the landscape (existing tools require both machines running), the idea (wake-on-demand orchestrator), the constraints (specific hardware, home network), and the architectural opinion (single controller container, WOL-based).

**Template:** See [[ho-seed-template|Project Seed Template]] (framework/templates/ho-seed-template.md) for the full template with section descriptions.

---

### 2.2 System Design

**What it is:** The structured technical vision. How the system works, what the major components are, how they connect, what technology choices anchor the architecture. Written for someone who needs to understand _what you're building_ at a systems level.

The System Design takes the seed's architectural opinions and turns them into decisions. The seed says "I think I need a database and a web frontend, and here's why." The System Design says "PostgreSQL, FastAPI, here's the data model, here's how the components connect." Every decision should be traceable back to the seed's core idea — if an architectural choice doesn't serve the project's stated purpose, it needs justification or removal.

**What it's NOT:** Implementation details. The System Design says "the controller sends a Wake-on-LAN packet, waits for SSH, runs syncoid, and shuts down the remote machine." It does NOT say "use paramiko with a 120-second timeout and poll every 5 seconds." Those decisions happen in individual hos.

**What "done" looks like:**

Someone reading this document should understand:

- The system architecture (major components and how they interact)
- Data flow (what goes in, what comes out, what's stored where)
- Technology stack (languages, frameworks, key libraries — with rationale)
- Deployment model (where does this run, how is it accessed)
- Scope boundaries (what's v1, what's future, what's explicitly out)

A good System Design includes at least one architecture diagram (even ASCII art) showing the major components and their relationships.

The System Design may also include a provisional ho sequence and a deferred-decisions table at the end. These are *starting material* for Kamae 4 (the Ho Overview) — they reflect the architecture's natural build order and the empirical decisions tied to specific architectural choices. The Ho Overview welcomes them but is not beholden to them; sequence and groupings evolve as the build is planned and executed.

**What "done" does NOT look like:**

- File-level project structure (that's the README or Ho 0)
- Step-by-step build instructions (that's individual hos)
- An exhaustive technology comparison (decide and move on)

**Relationship to what comes next:** The System Design is the input to the README. The System Design answers "how does it work." The README answers "how do I use it."

**Example from Kanyō:** The technical architecture section of Ho-00: detection pipeline diagram, infrastructure choices (Proxmox, Docker, ZFS), event detection types, data model. This was the strongest part of the combined document.

**Example from Hōzō:** The system architecture diagram (main server → WOL → remote backup box), the workflow sequence (wake → SSH → syncoid → verify → shutdown), the proposed component breakdown (controller container, remote agent, VPN layer).

---

### 2.3 README

**What it is:** The polished project scope, written as if the project already exists. This is the document that ships with the repository. It commits to scope by describing the finished thing — what it does, who it's for, how to get it, what using it feels like.

**Why write it now:** Writing the README before the code exists forces clarity about what "done" looks like. If you can't describe how someone would install and use the finished product, you don't yet know what you're building. The README is a forcing function for scope.

The README takes the System Design's decisions and makes them into concrete, user-facing scope. Its philosophical stem — what the project is _for_, who it serves, why it matters — comes from the seed. Its technical content — what it does, how it works, how to get it — comes from the System Design. The README is where intent meets specification.

The README is a **living document** — it changes continuously as the project develops. Details sharpen after each ho; features are added or cut; placeholders are replaced with real instructions. But it is not the only Kamae document that changes. The chain runs three mutability regimes (merge-decisions D4): the **seed** is a *living parti*, revised in place with deliberate dated revision notes when the project's core intent shifts (§2.1); the **README and ho overview** are *living-continuous*, edited freely as the work evolves; the **System Design** is *frozen* once committed, superseded only by dated addenda (kamae-N.M) rather than in-place edits. The README's core — what this project is and who it's for — should still trace back to the seed. When the README starts drifting from the seed's intent, that's a signal to revisit the seed and decide whether the intent has changed.

**What "done" looks like:**

The README should be publishable as-is on day one of the repository. The territory it covers is constant. How it covers that territory varies by project type.

**Territory (always covered):**

- Project name and one-sentence description
- What the project does (user-facing, not technical)
- What the project is not (scope boundaries, stated briefly)
- How to get it (install, deploy, or download — the delivery commitment)
- Requirements (what the user needs)
- How it works (appropriate depth for the audience)
- Development setup (for contributors)
- Status (what exists, what's in progress)
- License

**Emphasis varies by project type:**

_Products (GUI applications, user-facing tools):_ The README leads with vision and experience. "Usage" is experiential — a narrative of what a session feels like, not a command reference. Installation is simple (download, drag to Applications). Architecture is minimal or absent — the user doesn't need to know how it works internally. The README is closer to a landing page than a man page.

_Utilities (CLI tools, scripts, automation):_ The README leads with what it does and how to use it. "Usage" is functional — commands, flags, configuration, examples. Installation includes dependency management. Architecture may appear as a brief section for contributors. The README is closer to a reference document.

_Infrastructure (servers, containers, self-hosted services):_ The README leads with what it does and how to deploy it. "Usage" is operational — setup, configuration, monitoring. Installation is deployment (Docker, systemd, etc.). Architecture is relevant because the user is also the operator.

_Libraries/frameworks:_ The README leads with what problem it solves and how to integrate it. "Usage" is code examples. Installation is package management. Architecture is relevant because the user builds on top of it.

The skill (or the person writing the README) should be able to determine the project type from the seed and System Design without being told.

**What "done" does NOT look like:**

- A tutorial (that's what hos are for)
- An architecture document (that's the System Design)
- A marketing page (factual and experiential, not promotional)
- A frozen document — the README is *living-continuous* and evolves as the project develops. (Only the System Design is frozen; the seed and Ho Overview are living too — see the mutability regimes above.)

**Relationship to what comes next:** The README, along with the Seed and System Design, is fed to AI to generate the Ho Overview. It provides the concrete scope definition that constrains what the ho sequence needs to accomplish.

**Example from Kanyō (utility/infrastructure):** The repo structure, success criteria (minimum viable and stretch goals), and technology stack sections of Ho-00 served this purpose. A standalone README was not written until later. The appropriate format would have been: what it does, how to deploy, how to configure, how to access the web interface.

**Example from Hōzō (infrastructure):** The README.md included in the Ho-00 document — installation instructions, quick start with config example, requirements for controller and remote box, development setup. Strong example of the infrastructure README format.

**Example from Sutra (product):** The README leads with the identity statement ("Sutra is paper that remembers everything. You decide what matters."), describes the experience through the writer's vocabulary (Mark, Trail, Echo, Thread), includes a "Your First Session" narrative walkthrough, and commits to the delivery method (signed .dmg, direct download). Commands, configuration, and architecture are absent from the user-facing sections — the app is the interface.

---

### 2.4 Ho Overview

**What it is:** The sequence plan. What hos are needed, in what order, with what dependencies. This is the project arc made concrete — it turns the System Design and README scope into a buildable sequence of bounded sessions.

The Ho Overview is possible precisely because the upstream documents have already made the hard decisions. You can't plan a build order for a system whose architecture is undecided. You can't scope sessions for a project whose boundaries are undefined. The Seed established the core idea. The System Design committed to architecture. The README defined scope. The Ho Overview sequences the execution.

**What it's NOT:** The individual hos themselves. The Ho Overview says "Ho 3 implements the backup workflow: wake, SSH, syncoid, verify, shutdown." It does NOT provide the step-by-step instructions for doing that work. Those come from writing the actual ho using the appropriate template.

**What "done" looks like:**

The Ho Overview should define:

- **Phase structure as the primary organizing principle.** Phases come first; hos populate phases. Each phase has a paragraph describing what it produces and what's true at the end of the phase that wasn't true at the start. Hos within a phase are nested under the phase header. The phase structure makes the architecture visible at the planning level.
- For each ho: title, narrative (3–5 sentences in plain English), dependencies, what's in scope (light), what's out of scope (light), and any decisions the ho resolves.
- Release tags at phase boundaries (v0.1, v0.2 … v1.0) — each completed phase produces a tagged release that marks "this phase is done."
- Explicit identification of what's in the arc vs. what's deferred.

**Roadmap.** In K4's YAML frontmatter, `roadmap` lists each designed ho once, in planned order, including hos awaiting a K5. Each entry has `ho` (the exact identifier as a quoted string, e.g. `"07.1"`), `title`, and `phase` (the phase name). K5 uses the same quoted identifier. The Markdown body carries the design discussion.

When a planned ho is added or split, update the roadmap in the same change. Keep the parent entry and give each child a `parent` field containing its immediate parent's exact quoted `ho` identifier. The entries stay in one ordered list. Present the split as a tree in the body, following those links. When the children take over all the parent's work, mark the parent `disposition: split`. It remains visible as their parent and contributes no separate upcoming ho. If the parent retains work of its own, leave its disposition unset. For work dropped before K5, keep its address and mark it `disposition: abandoned`.

K5 owns execution status, agent tasks, and commit ranges. K6 owns `NEXT`. Opening or closing a ho requires no edit to `roadmap`.

The Ho Overview welcomes the System Design's first-pass ho sequence and deferred-decisions table as starting material. It is not beholden to them: the two documents serve different purposes and evolve at different speeds, and do not need to mirror each other. Decisions deferred from the System Design are rendered **inline with the ho that resolves them**, not as a master table — when the practitioner is reading or executing a given ho, the decisions that ho is supposed to resolve are visible in that ho's section. Anything that doesn't tie to a specific v1 ho — visual identity, post-v1 features — is enumerated at the end of the Ho Overview under "Other deferred decisions."

**What "done" does NOT look like:**

- Detailed ho content (that's what templates are for)
- A rigid contract (the arc will change as the project develops)
- Every possible ho identified (new hos emerge mid-project; that's expected and fine)

**Relationship to what comes next:** The Ho Overview is the document from which individual hos are written. Feed the Ho Overview plus the relevant template to AI and ask it to generate Ho N.

**Example from Kanyō:** The "Ho Structure" section of Ho-00 that outlined the phases (Foundation → Automation → Frontend → Polish) with specific ho titles and scope. Compact but sufficient.

**Example from Hōzō:** Not yet written as a standalone document. The Ho-00 project setup document was written directly, effectively skipping this step. The framework formalizes what Kanyō did informally.

**The build record.** The Ho Overview is a *forward* plan — the map, not the territory. For builds that want a running account of what actually happened, an **append-only build-record log** may be grafted onto the *tail* of the overview: one entry per ho close and per replan checkpoint, added below the forward plan, never rewritten. The forward plan above stays *living-continuous* (hos split or are inserted); the record below is *cold* and append-only — it obeys forward-only like any closed record. Each entry takes the shape of a **state-summary block** — COMPLETED / NEXT / ACTION ITEMS or BLOCKS / PROJECT LIFECYCLE (`kamae | dev | beta | production`) — with as much surrounding prose as the moment warrants (the question a checkpoint asked, the evidence, the practitioner's ruling). This turns K4 from a pure plan into a plan with its own history grown onto it, and it is the practitioner-facing (public, canonical) half of cross-session continuity: the [[cross-session-continuity|working-memory handoff]] (framework/structure/cross-session-continuity.md) is the agent's private *hot* cache, while the build record is the human's *cold* ledger. Originated in the pālana pilot ([[continuity-discipline|5.3]] (examples/palana-autonomous/continuity-discipline.md)); its continuity role is specified in [[cross-session-continuity|Cross-Session Continuity]] (framework/structure/cross-session-continuity.md).

**The ho-status companion (the roster).** Where the build record is a *log* — what happened, in order — the ho-status companion is a *roster*: a standing snapshot of every phase and ho, showing where each one stands right now. Log answers "what happened when"; roster answers "where does everything stand." It is **derived, not authored** — a render of ho frontmatter (`title`, `description`, `status`, `closed`) over the overview's phase order, never a hand-maintained second source, since a hand-kept table drifts from the frontmatter it duplicates. One source, three renders: a machine `ho-status.json` feed, an in-repo `ho-status.md` glance, and a cross-project HTML dashboard.

The artifacts live in a per-repo **`metadata/` zone at the repo root** — the home for derived machine state, shared with the keisaku cache. Its **visibility is explicit**: private process work keeps exact metadata private too, because a full roster of ho titles is at least as sensitive as the hos; a public process showcase publishes metadata only through its own sanitized export policy. The cross-project dashboard reads local working trees, so it aggregates every repo regardless of parent-repo tracking.

`ho-status.json` is the feed:

```json
{
  "schema": "ho-status/1",
  "project": "<slug>",
  "generated_at": null,
  "source": { "overview": "ho-process/kamae-4-<project>-ho-overview.md", "hos_dir": "ho-process/hos/" },
  "summary": { "hos": 0, "drafted": 0, "complete": 0, "planned": 0 },
  "phases": [
    {
      "name": "<phase name>", "release": "v0.1", "released": true,
      "hos": [
        { "number": "ho-00", "title": "<headline>", "description": "<one sentence>",
          "state": "complete", "completed": "2026-07-02", "superseded_by": null, "notes": "" }
      ]
    }
  ]
}
```

The roster's per-ho field is a single `state` enum — `planned` (designed work awaiting K5) · `drafted` (document exists, work unfinished) · `complete` · `superseded` · `retired` (dead number, no work lands here) derived from K5 frontmatter when present. For an entry without K5, `disposition: split` maps to `superseded`, `disposition: abandoned` to `retired`, and an omitted disposition to `planned`. The tree labels a split parent **split** and shows its children in roadmap order. `summary` is the light two-number block the keisaku cache reads; the full roster stays in this file.

`ho-status.md` is the glance: grouped by the overview's phases with release tags in the phase headers, one row per ho — `Ho | Title | What it is | Doc | Done | Completed | Notes`, where `Doc` (is the Kamae-5 document drafted) and `Done` (is the work complete) are ✅/❌/— glyphs derived from `state`. A `GENERATED — do not hand-edit` header names the sources; a footer records the last refresh.

The roster is regenerated at every State Memory write (§2.7), if it needs updating — the same cadence as the state-summary block, since a ho close is a K6 write; the cold record wins on conflict. Its refresh discipline is specified with the write cadence in [[cross-session-continuity|Cross-Session Continuity]] (framework/structure/cross-session-continuity.md).

---

### 2.5 Per-Ho Documents (Kamae 5)

**What it is:** The bounded scope for a single working session, written at the start of executing each ho. A per-ho document takes a position from the Ho Overview and turns it into something the practitioner and the agent can work against in one session. Each ho gets its own document.

Per-ho documents are the fifth link in the chain — **Kamae 5** — but they differ from the four framing documents in *when* they are produced. The framing documents (§§2.1–2.4) are written up front, before any ho runs. The per-ho document is written later, at build time, one per ho, using the same kamae logic: getting in stance before doing the work. It is a framing document for one session rather than for the whole project — which is why the chain has four *framing* documents but six links (the fifth is this per-ho layer; the sixth is the **State Memory**, §2.7).

**What it's NOT:** A restatement of what's in the Ho Overview. A vague description of "the next thing to do." A document written after the work is done. The per-ho document is the *plan* for the session, written *before* the work begins.

**What "done" looks like:**

A per-ho document should define:

- The ho's heading and number (matching the Ho Overview)
- A short narrative of what the ho accomplishes
- Explicit dependencies (what must be in place before this ho can start)
- What's in scope, in concrete enough detail that the agent can execute against it
- What "done" means — concrete acceptance criteria, including the verification and validation gates the ho commits to
- What's out of scope (boundaries the agent should refuse to cross)
- Decisions the ho resolves, with the criteria for resolving them

**What "done" does NOT look like:**

- Implementation specifics the agent should determine ("use this exact algorithm")
- Architectural decisions that belong upstream ("decide Postgres or SQLite")
- A walkthrough of every file the agent will touch (over-specifies)

**Relationship to the chain:** The per-ho document is what the agent reads at session start — the most direct manifestation of the encoded environment, telling the agent exactly what success looks like for this session. It is generated from the Ho Overview (§2.4): feed the overview plus the relevant shape template to AI and write the ho. Its filename convention is given with the rest of the chain in §2.6.

**Example from Kanyō:** Each ho document in the pilot served this function, though they varied in how strictly they encoded acceptance criteria. The framework formalizes the role they were already playing.

---

### 2.6 Filenames and Location

The single-instance Kamae documents live under the project's canonical process root, with the README at the repo root. The canonical root is `ho-process/` for an ordinary private record and `ho-process-private/` for a public project's nested-private posture; when that project also publishes a process showcase, tracked `ho-process/` is generated public output and never the working source (see [[process-publication-boundary|Process Publication Boundary]] (framework/structure/process-publication-boundary.md)).

**Pattern:** `kamae-<N>-<project>-<doctype>.md` for documents 1, 2, 4, and 6. The README (Kamae 3) is the canonical repo-root `README.md` and does *not* take a `kamae-3-` prefix — it ships as the public face of the repository under its standard name.

| Kamae | Document | Path |
|---|---|---|
| 1 | Seed | `<process-root>/kamae-1-<project>-seed.md` |
| 2 | System Design | `<process-root>/kamae-2-<project>-system-design.md` |
| 3 | README | `README.md` (repo root) |
| 4 | Ho Overview | `<process-root>/kamae-4-<project>-ho-overview.md` |
| 6 | State Memory | `<process-root>/kamae-6-<project>-state-memory.md` (§2.7) |

`<project>` is the project's short slug in kebab-case (e.g., `shodo`, `hozo`, `kanyo`). It matches the slug used elsewhere in the project (repo name, package name) so the filenames are predictable from any one of them.

**Per-ho documents** (the Kamae 5 phase) live under `<process-root>/hos/` and follow the [[ho-structure|ho filename convention]] (framework/structure/ho-structure.md §3.6): `ho-<number>-<slug>.md`. **Child agent-task specs** live under `<process-root>/agent-tasks/` and follow `Ho-<NN>-AT-<NN>.md` (see [[ho-task-decomposition|Ho Task Decomposition]] (framework/structure/ho-task-decomposition.md) §4.2).

**Project-specific layers** also live under the canonical process root as the project needs them: `notes/` (dated pre-ho findings a later ho cites via `builds-on:`), `learning/` (post-execution learning walkthroughs — see [[artifact-type-registry|Artifact Type Registry]] (framework/structure/artifact-type-registry.md) §4.1), and `ideas.md` (the **idea log** — the forward-only backlog of what the project might do next; convention in [[idea-log|The Idea Log]] (framework/structure/idea-log.md) §2.13). These are optional and project-shaped; not every project carries all three.

**Derived machine state** lives in a **`metadata/` zone at the repo root** — *not* under the canonical process root, because a project may keep its process private while still publishing a light state cache. It holds `ho-status.json` + `ho-status.md` (the ho-status companion, §2.4) and `keisaku.json` (the cross-project cache). The zone is generated, never hand-edited; exact metadata follows the private process boundary, and any public metadata is a separately sanitized derivative rather than an inherited side effect. A cross-project dashboard globs `*/metadata/*.json` across working trees.

The `kamae-N-` prefix exists because these documents are read together as a chain — directory sort order then reflects the conceptual order, and the prefix immediately identifies which Kamae document an arbitrary file is. The README is the only exception, and it is exempted deliberately: it must be discoverable as `README.md` by every tool, host, and reader that touches the repo.

---

### 2.7 Kamae 6: State Memory

**What it is:** The build's living cross-session memory — one per project, always present, written continuously as the build runs. The four framing documents (§§2.1–2.4) get the *project* into stance once; the per-ho documents (§2.5) get each *session* into stance; the State Memory is how a *returning* session gets back into stance after its context is wiped. It is the first thing a fresh agent reads to reconstitute where the build is, without re-deriving it from the whole chain. Alone among the six links it is *living and reflexive* — never "done" until the project is, and holding the running state of the other five so a new session can pick them up.

**The body grows by event-gated accretion.** The file is always present — that is the whole point: there is one clear, fixed place the state lives. What varies is how much *body* accrues beneath the block, and that is decided by what the build actually encounters, not by a mode declared up front: sealed decisions appear with the first practitioner ruling that supersedes the chain (banked cold at that same moment); the do-not-rediscover traps with the first hard-won finding; queues with the first deferred item; and the dense per-ho log, the practitioner's verbatim voice, and the alert heartbeat switch on when the human stops watching — the only genuinely mode-gated tier. The two build modes remain real as descriptions of the common endpoints: **active-oversight** builds (human watching, carrying much of the thread) typically settle at the shallow levels, while **autonomous / human-as-designer** builds run the full body — it does the human's two vanished jobs, holding intent between sessions and being what the build reconstitutes from, paired with the heartbeat as the asynchronous substitute for presence. That is the mode the pālana pilot proved ([[continuity-discipline|5.3]] (examples/palana-autonomous/continuity-discipline.md)).

**The always-present minimum — the state-summary block.** Pinned at the top of the file, refreshed at every ho close and every session end:

```
**STATE-SUMMARY**
- **COMPLETED** — what was just finished.
- **NEXT** — the single pointer to what comes next.
- **ACTION ITEMS / BLOCKS** — open items, and anything blocking (loudly, never buried).
- **PROJECT LIFECYCLE** — kamae | dev | beta | production.
```

Fixed labels, fixed order — human-glanceable and machine-parseable (a hook surface). Every project's State Memory carries this block, however short or attended the build.

**The body — the working-memory handoff.** Beneath the block the file grows into the full handoff when the build needs it (autonomous / long builds): sealed decisions (constitutional — dated, attributed, never relitigated), a dense per-ho log (commit / tests / coverage / CI, each with a `NEXT:` pointer), a do-not-rediscover traps section, queues, and the practitioner's voice verbatim.

**Authority and upkeep.** The State Memory is HOT — mutable, non-canonical, subordinate to the cold record (git, per-ho Reflect, the K4 build record); the cold record wins on conflict. It holds no original authority: a sealed decision is banked in a cold canonical home at the moment of sealing (a Kamae addendum, a dated seed revision, a new ho, or a build-record entry), and the K6 copy is the cache of that record. It is kept honest by the freshness rule (update at every real pause — a stale memory misleads *confidently*), and kept from bloating by **graduated-and-preserving compaction**: the active ho untouched, recent closed hos lightly trimmed, closed phases collapsed to a phase state-summary at phase close — but sealed decisions, the do-not-rediscover traps, and the current block are *never* pruned, and no lesson is deleted until it is verified banked in a cold canonical home. The full specification — including the accretion ladder, the compaction cadence and size tripwire, and the publication election — lives in [[cross-session-continuity|Cross-Session Continuity]] (framework/structure/cross-session-continuity.md).

**Location and privacy:** `<process-root>/kamae-6-<project>-state-memory.md` — the path is fixed inside the root declared by project instructions, so the next session and any hook know where to look. The file is **private by default**: its body is written raw, in the practitioner's actual voice, never for an audience. A private project tracks `ho-process/`; a public project versions ignored `ho-process-private/` as a nested private repository; a public showcase generates sanitized `ho-process/` from that source under the 2.15 publication contract; running the private tree unversioned is the legitimate floor (see Cross-Session Continuity §10).

---

## 3. The Chain

The chain reads in order. Each framing document takes the previous one's output and narrows what's possible — opinions into decisions, decisions into scope, scope into a buildable sequence — and the sequence generates the per-ho documents that carry the work into sessions:

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  SEED              "Here's the problem, the territory,       │
│  (core idea)        and what I think should exist."          │
│                     → Problem, landscape, vision, audience,  │
│                       constraints, architectural opinion     │
│                                                              │
│         ↓ opinions become decisions                          │
│                                                              │
│  SYSTEM DESIGN     "Here's how it would work."               │
│  (architecture)     → Components, data flow, tech stack      │
│                                                              │
│         ↓ decisions become scope                             │
│                                                              │
│  README            "Here's what it does and how to use it."  │
│  (polished scope)   → Install, usage, requirements           │
│                                                              │
│         ↓ scope becomes sequence                             │
│                                                              │
│  HO OVERVIEW       "Here's how we build it."                 │
│  (sequence plan)    → Numbered hos, dependencies, phases     │
│                                                              │
│         ↓ generates                                          │
│                                                              │
│  PER-HO DOCUMENTS  "Here's what to do in this session."      │
│  (from templates)   → Parts, verification, devlog            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

Commitment increases down the chain, at two scales. The project-scale ladder is the framing four: the seed (K1) is exploratory — opinions are provisional, architecture is directional, scope is approximate; the System Design (K2) commits to architecture; the README (K3) commits to scope; the Ho Overview (K4) commits to a build order. The per-ho documents (K5) carry commitment at session scale — each one commits a single session to bounded work, the pre-action stance for one ho.

The **State Memory (K6)** commits nothing — it records. It is not a further narrowing of possibility but the build's living record of *where it is*, written continuously as the chain executes and read first by every returning session. Preparation commits; the pre-action commits; the record keeps the place. See §2.7.

**The chain is not always linear.** Writing the System Design may reveal that the seed's vision is too broad. Writing the README may expose a gap in the System Design. Writing the Ho Overview may reveal that a component needs to be split across multiple hos that weren't obvious from the System Design alone. Expect to loop back and revise earlier documents as later ones surface problems.

**The seed persists as the evaluative reference.** When looping back, the question is always: does this revision serve the core idea? If the System Design is fighting the seed, either the architecture needs to change or the seed does. Making that distinction consciously — rather than letting the project drift — is one of the most important disciplines in the framing phase.

---

## 4. When to Do What

### For a Brand-New Project

Write all four framing documents in order. Don't skip steps. The seed might take an hour or two — but the precedential thinking that feeds it may have taken days, weeks, or longer. The System Design might take an hour. The README might take 30 minutes. The Ho Overview might take an hour. Total investment in the documents themselves: 3–5 hours before writing any hos.

The seed's time budget is different from the other documents because it draws on upstream work. The precedential thinking — researching the landscape, trying existing tools, talking to people who have the problem — may happen over days or weeks before you sit down to write the seed. The writing itself captures what you've already been thinking. The other three documents are produced in a more concentrated burst, each building on the last.

This is not wasted time. It's the cheapest place to discover that your scope is wrong, your architecture doesn't work, or your project needs to be split into two projects. Fixing these problems in the framing phase costs hours. Fixing them in Ho 6 costs weeks.

### For a Project That Already Has Momentum

If you've already started building (as happened with Kanyō), you can write the framing documents retroactively. This is less about planning and more about _documenting decisions that were already made_ — which still has value, because it surfaces implicit assumptions and makes the arc visible.

Writing the seed retroactively is particularly valuable. The precedential thinking already happened — you already know the landscape, the constraints, the core idea. Writing it down creates the evaluative reference that lets you assess whether your in-progress decisions still serve the original intent.

### For a Follow-Up Project Using Existing Patterns

If you've completed one project with the Ho System and are starting a second (as with Hōzō following Kanyō), the framing phase is faster. You already know the methodology, the templates, and the rhythm. The seed and System Design are where the new thinking happens. The README and Ho Overview follow established patterns.

### For a Ri-Stage Practitioner: Declared Compression

A ri-stage practitioner who has internalized the chain may **combine or skip layers** — folding the seed and System Design into one document, or running an arc off an existing record (an audit, a prior project's artifacts) instead of authoring a fresh chain. This is legitimate, but only as a **declared compression**: the move is written down where the next session will read it — a note at the top of the compressed document naming what was combined and why — never a silent elision. The declaration is what keeps the result accountable: a reader can still see what the project committed to and in what order, which is the whole point of the chain. The move, done in the open, is a *declared compression*; the result is a **compressed chain**. Silent skipping is drift, not compression. (Canonical declared instance: sageframe-mcp's ho-00; this framework's own ho overview runs on a declared compressed chain.)

---

## 5. Relationship to the Project Arc

Project Framing produces the _plan_. The Project Arc is the _execution_. The Ho Overview is the bridge between them — it's the last framing document and the first arc document.

The project arc phases (from the [[design-seed-v1|Design Seed]] (practitioner/archive/design-seed-v1.md) §3.2):

|Phase|Hos|Focus|
|---|---|---|
|**Orientation**|0–0.5|Tooling, environment, mental model formation|
|**Foundation**|1–2|Project structure, core infrastructure, first working component|
|**Construction**|3–6|Primary system capabilities, iterative build-out|
|**Integration**|7–9|Assembly, deployment, system-level concerns|
|**Polish & Launch**|10+|Refinement, documentation, public deployment|

The Ho Overview assigns each planned ho to a phase. Individual hos may shift between phases as the project develops — that's expected. The arc is a guide, not a contract.

---

## 6. What This Document Does NOT Cover

**How to engage AI at each stage.** The framing documents are natural places for AI collaboration (developing a seed through conversation, evaluating architecture decisions, generating a ho sequence from a system design). But the _how_ — what prompts to use, which AI mode (thinking vs. agent) is appropriate, how to evaluate AI suggestions at each stage — is a facilitation concern, not a structural one. That guidance lives in the facilitation layer, not here.

**How to facilitate seed development.** The [[ho-seed-template|Project Seed Template]] (framework/templates/ho-seed-template.md) defines the structure. How to coach someone through precedential thinking, how to diagnose a thin seed, how to probe rather than prompt — that's facilitation work, not structural specification.

**How to write good hos from the Ho Overview.** That's what the ho templates (`framework/templates/`) are for. The Ho Overview tells you _what_ to write. The template tells you _how_ to structure it.

**How to adapt the framing process for different project types.** The framing chain — the four framing documents — was developed from software projects. Whether it applies unchanged to other domains (data analysis, research, hardware, writing) is an open question. See [[design-seed-v1|Design Seed §6]] (practitioner/archive/design-seed-v1.md) for open questions about domain adaptation.

---

## 7. The Kanyō Evidence

The Kanyō pilot combined all four framing concerns into a single Ho-00 document (351 lines). This worked well enough for a single-learner pilot, but it had consequences:

**What combining them cost:**

- The seed (origin story, vision, landscape research) and the technical architecture were interleaved, making it hard to update one without touching the other.
- The ho sequence was embedded at the end rather than being a first-class document that could be revised independently as the project evolved.
- Tool guidance (Claude vs. Claude Code vs. Copilot) was mixed into the overview rather than being part of individual ho templates. This meant it was read once and then forgotten, rather than being reinforced at each session.
- The README wasn't written as a standalone document until well into the project, which meant the "what does done look like?" question was answered implicitly rather than explicitly.

**What was invisible:**

- The seed phase happened but was never documented. The builder's background in systems architecture and design education meant the precedential thinking — understanding the problem space, researching existing tools, defining the core idea — happened naturally, as internalized practice. The framework now makes this phase explicit so it can be taught and facilitated with learners who haven't developed that discipline yet.

**What combining them got right:**

- Everything was in one place. The learner could read one document and understand the whole project.
- The document was written with genuine enthusiasm, which matters for motivation.
- It was fast to produce — no ceremony, just write it.

The framework separates these concerns not because the combined approach failed, but because separated concerns are easier to maintain, revise, and reuse across projects. The overhead is small (four short documents instead of one long one) and the clarity gain is significant.

---

## 8. Related Framework Documents

- [[design-seed-v1|Design Seed]] (practitioner/archive/design-seed-v1.md) — The Ho System's founding design document (archived)
- [[ho-seed-template|Project Seed Template]] (framework/templates/ho-seed-template.md) — Template for the first Kamae document
- [[shu-ha-ri|Shu-Ha-Ri Progression]] (framework/structure/shu-ha-ri.md) — How ho structure adapts to learner development
- [[shu-ho-template|Shu Ho Template]] (framework/templates/shu-ho-template.md) — Template for writing prescriptive ho sessions
- [[project-arc|Project Arc]] (framework/structure/project-arc.md) — How hos sequence into complete project arcs
- [[operating-discipline|The Operating Discipline]] (practitioner/operating-discipline.md) — The practitioner-scope canonical document (how the practitioner works, across projects)

---

_This document is part of the Ho System framework. It describes the structural specification for the Project Framing phase. For guidance on facilitating Project Framing with learners — including AI engagement strategies, prompting patterns, and coaching protocols — see the facilitation layer (proprietary)._
