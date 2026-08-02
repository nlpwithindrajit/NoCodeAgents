# NoCode Agents Workshop — Structured Course Design

**Date:** 2026-08-02
**Status:** Approved design, ready for implementation planning

## Goal

Turn the existing day plan into a runnable course: ten sessions (Weeks 2–6), each with one
solo activity, one group activity, and a homework assignment, all written as step-by-step
instructions a participant can follow without the facilitator narrating.

Week 1 (Modules 1–3 + Knowledge Check I) is already delivered and stays as a record. It is
not rewritten.

## Source of truth

`Agentic-AI-Workflow-Automation-Workshop Core Content.pptx` — 79 slides covering Modules
1–15. Activities bind to the deck's own frameworks, tables, examples and hands-on
challenges. Where an activity needs a concrete input the deck does not supply (a sample
email, a nasty test message), the packet supplies it and marks it as facilitator-provided
material, never as new doctrine.

The deck is **not** committed to the repository — it carries third-party branding. See
"Publishing constraints."

## Decisions

| Decision | Choice |
|---|---|
| Scope | Weeks 2–6 — 10 sessions. Week 1 untouched. |
| Assignment | In-session handout **and** linked homework, per day. |
| Organisation | Split by audience: `facilitator/` and `participants/`. |
| Assessment | Named deliverable per activity. No rubrics. Knowledge Checks I–III remain the only assessment points. |
| Tool access | Cohort has Claude.ai, Zapier free + Gmail, Miro free + n8n cloud trial, and MS 365 / Copilot licences. Every day can be hands-on. |

## Architecture

### The spine: one agent per group, built in layers

Each of the six standing groups owns a running subject (G1 recruiting, G2 sales brief,
G3 pharma deviation triage, G4 KYC routing, G5 program management, G6 invoice approvals).
That subject's agent gains exactly one layer per session. Nothing is built twice, and
nothing is thrown away.

Weeks 2–4 build the agent. Weeks 5–6 make it shippable, working down the deck's
production-readiness checklist (slide 79).

### Solo feeds group

Within a day, the solo activity in teaching block 1 produces a **component**; the group
activity in block 2 **assembles** those components. Three members arrive at the breakout
each holding a piece, which is the specific countermeasure to the online-breakout failure
where one person drives and two spectate.

The feed is stated explicitly in every packet — a group activity step that names which
solo output it consumes.

### Standing roles, rotated

Groups of three assign, per day: **Driver** (shares screen, builds), **Tester** (feeds
edge cases and adversarial inputs), **Scribe** (captures the deliverable, posts it,
presents at the gallery walk). Roles rotate each session so no one drives twice before
everyone has driven once. The packet header states that day's rotation.

### Three surfaces, no more

One Miro board (six frames, G1–G6), one shared doc (six group sections), and chat for
screenshots. A fourth surface is where deliverables get lost in an online cohort.

### The Agent Dossier is the deck's checklist

Each group's section of the shared doc is structured as the ten production-readiness
items from slide 79. Each item is filled on a named day:

| # | Checklist item (slide 79) | Produced on |
|---|---|---|
| 1 | QUART metrics defined for each agent before launch | W6 D1 |
| 2 | Baseline (manual) performance measured and documented | W6 D1 |
| 3 | Cost-benefit analysis completed and shared with stakeholders | W5 D1 (ROI line), confirmed W6 D1 |
| 4 | Human-in-the-loop pattern selected and implemented | W6 D1 |
| 5 | Confidence scoring added to critical decision prompts | W6 D1 (solo) |
| 6 | Audit logging active with 90-day retention policy | W6 D1 |
| 7 | All 4 security threats addressed in architecture review | W6 D2 |
| 8 | PII handling rules documented and enforced | W6 D2 |
| 9 | All 4 guardrails configured at infrastructure level | W6 D2 |
| 10 | Agent documentation generated and stored in NotebookLM | W5 D2 |

The Week 6 Day 2 capstone showcase is this list ticked live against the dossier. The
showcase is therefore an assembly of work already done, not a new build under pressure.

## The ten sessions

Each session keeps the existing 3-hour skeleton: 0:00–0:10 welcome and outcomes,
0:10–1:20 teaching block 1 containing the solo activity, 1:20–1:35 break, 1:35–2:45
teaching block 2 containing the group activity, 2:45–3:00 recap, homework, teaser.

Solo activities run 25–30 minutes inside block 1. Group activities run 45 minutes inside
block 2, including the gallery walk.

### W2 D1 · Module 4 — Visualization & Workflow Mapping

- **Deck anchors:** Mermaid syntax quick reference (slide 25); sequence diagrams and state
  machines, including the orphaned-state failure (26); Miro blueprint zones — Trigger Zone,
  Decision Cluster with confidence thresholds annotated, Tool Palette with rate limits and
  fallback paths, Output Layer with format requirements and SLA targets (28);
  Trigger → Perception → Reasoning → Action (30); short-term context vs long-term memory (31).
- **Solo:** own process → Mermaid via Claude, render at mermaid.live, hand-edit one branch,
  re-render. Stuck rule: paste the failing code back and ask Claude to fix it.
- **Group:** populate the group's Miro frame across all four blueprint zones, minimum one
  sticky marked HUMAN APPROVES.
- **Feed:** the Decision Cluster must reuse at least one decision diamond lifted from a
  member's solo Mermaid diagram.
- **Deliverables:** solo — rendered diagram in chat. Group — populated Miro frame.
- **Homework:** refine the diagram to ≤12 nodes.

### W2 D2 · Module 5 — The Claude Suite

- **Deck anchors:** 200K context (33); native tool use and structured JSON output mode,
  with enum enforcement and null-safe fields (34); Artifacts, and the deck's own 20-minute
  ticket classifier-router challenge (35); semantic vs keyword vs hybrid retrieval with
  cross-encoder re-ranker (36); extended thinking for compliance auditing, debugging,
  trust building, bias detection (37).
- **Solo:** summarize an email as prose, then extract the same email to a fixed JSON schema;
  run a deliberately sarcastic multi-intent message and see whose schema survives.
- **Group:** build an Artifact classifier-router for the group subject — classify into 3–4
  categories, show the queue it routes to and whether a human must approve; iterate with
  "add a confidence score" and "make low-confidence route to human review."
- **Feed:** the group merges its three members' solo schemas into one canonical field set;
  the Artifact must emit exactly those fields.
- **Deliverables:** solo — JSON schema. Group — Artifact link plus canonical schema in the dossier.
- **Homework:** paste one sanitized long document into Claude, ask three cross-referencing questions.

### W3 D1 · Module 6 — Connectors & Integration Patterns + Knowledge Check II

- **Deck anchors:** connector ecosystem table across CRM, Ticketing, Messaging, Database,
  Document — each with its critical consideration (40); Fan-out, Fan-in, Chained (41);
  Source–Agent–Destination schema (42); Knowledge Check II scenarios A/B/C (43).
- **Solo:** pattern-naming drill on five one-line scenarios, then populate
  Source–Agent–Destination for own process.
- **Group:** Knowledge Check II — Diagram Gap, Context Collapse, Integration Bottleneck.
  The deck requires a Mermaid diagram or structured schema, not a verbal answer.
- **Feed:** members' solo Source–Agent–Destination maps are the candidates the group draws
  its integration pattern from.
- **Deliverables:** solo — completed schema. Group — diagram or schema screenshot per scenario.
- **Homework:** connector table for the group agent — system, field mapping, rate limit, permission.

### W3 D2 · Module 7 — Miro ↔ Jira Agent

- **Deck anchors:** Design → Extract → Translate → Execute (44); Miro REST API
  `GET /v2/boards/{board_id}/items` and its JSON item shape (45); translation engine —
  Miro parsing, field mapping, Jira creation, with acceptance criteria inferred from shape
  content and connectors (46); board as source of truth, bidirectional sync (47).
- **Solo:** three rows of board element → Jira artifact → acceptance criterion, from own diagram.
- **Group:** full translation table off the group's Week 2 Miro frame; one row presented each.
- **Feed:** members bring rows; the group standardises acceptance-criterion wording across them.
- **Deliverables:** solo — three rows. Group — translation table in the dossier.
- **Homework:** acceptance criteria for the agent's riskiest step.

### W4 D1 · Module 8 — Zapier

- **Deck anchors:** polling vs instant triggers, actions, filters and paths, execution
  constraints — task limits, 30-second step timeout, 100MB payload, replay-on-error (49);
  the Gmail → Claude → Jira → Slack chain with a sub-60-second latency target (50);
  polling latency, 2–15 s per LLM call, queue backpressure (51).
- **Solo:** sign up, build and publish Gmail trigger → Email by Zapier action, send a
  matching mail, watch it fire. The polling delay is the lesson, not a defect.
- **Group:** extend one member's live Zap toward the group subject with a filter or path
  plus an AI step; label every step Trigger / Perception / Reasoning / Action.
- **Feed:** the group can only extend a Zap a member actually got working — the fallback
  artifact covers a group where nobody did.
- **Deliverables:** solo — screenshot of a fired Zap. Group — annotated multi-step Zap.
- **Homework:** add a second path, record the observed trigger-to-action latency.

### W4 D2 · Module 9 — n8n + Knowledge Check III

- **Deck anchors:** self-hosted vs cloud across data residency, cost, customization,
  maintenance, compliance (53); IF/Switch nodes, data loops over 500 records, error catch
  and retry with exponential backoff, and the deck's chaos exercise (54); webhooks,
  split-in-batches, worker/Redis/PostgreSQL scaling (55); Knowledge Check III A/B/C (56).
- **Solo:** build an IF/Switch route, break the endpoint deliberately, observe the silent
  failure, then add error-catch plus retry and re-run.
- **Group:** Knowledge Check III — Compliance Constraint, Velocity Problem, Scale Cliff.
  The deck requires written architecture diagrams and a full-group critique where teams
  attack each other's failure modes.
- **Feed:** the silent failure each member actually saw becomes cited evidence in the
  compliance and scale arguments.
- **Deliverables:** solo — before/after execution log. Group — three architecture diagrams.
- **Homework:** error-handling table — failure → detection → retry or escalate.

### W5 D1 · Module 10 — MS 365 & Copilot

Hands-on rather than paper, because the cohort holds licences.

- **Deck anchors:** Graph API as the master key, one scoped OAuth token across mail, Teams,
  SharePoint, calendar, Azure AD; Teams bots, Outlook add-ins, SharePoint webhooks, Power
  Automate (58); the five-stage Invoice Approval Agent — Outlook detection → Claude field
  extraction → Teams approval → SharePoint storage → accounting update (59); RBAC, where an
  agent must never exceed the human it acts for, and GCC / GCC High / DoD data residency (60).
- **Solo:** use Copilot in your own tenant to extract fields from a mail item; note exactly
  where RBAC stops it.
- **Group:** map the Invoice Approval blueprint onto the group subject — who performs each
  stage manually today, how long it takes — then compute the ROI line using the deck's
  formula (hours saved/week × hourly cost × 52). G6 presents first; it is their subject.
- **Feed:** solo RBAC observations populate the permission column of the group blueprint.
- **Deliverables:** solo — RBAC note. Group — blueprint with ROI line (checklist item 3).
- **Homework:** ROI line for your own process.

### W5 D2 · Module 11 — Google AI Labs

- **Deck anchors:** Vertex, Workspace triggers, Search grounding, Duet (61, 64); NotebookLM
  playbook architecture — source ingestion, structured Q&A generation, audio overviews,
  continuous sync (62); Upload → Generate → Refine → Export (63); the dynamic pricing
  pattern — pre-quote query, live benchmarking, dynamic adjustment — and the deck's warning
  that experimental tools change without notice, so always build fallback logic (64);
  **Hands-On Challenge #27** (64).
- **Solo:** Challenge #27 verbatim — upload Week 2 diagram and blueprint notes to
  NotebookLM, generate a structured playbook, refine with two follow-up prompts, export.
- **Group:** re-apply the dynamic pricing grounding pattern to the group subject, and write
  the fallback logic for when the grounded source is unavailable.
- **Feed:** the group's grounding steps are written as an addendum to members' playbooks.
- **Deliverables:** solo — exported playbook. Group — grounded design plus fallback
  (checklist item 10).
- **Homework:** fold the fallback paragraph into the playbook.

### W6 D1 · Modules 12 + 13 — Metrics, Governance, Human-in-the-Loop

- **Deck anchors:** no universal metric, KPI-per-use-case table, QUART — Quantity, Unit
  accuracy, Autonomy, Response time, Time-to-value (66); baselines, no baseline = no proof
  of value (67); four core dashboard metrics and the cost-benefit formula (68); the
  five-component governance doc and the approval matrix, including "any PII change → human
  review" and "external communication → draft + approve" (70); the three HITL patterns —
  review before action, auto-action plus monitoring, confidence-based escalation — the
  confidence clause "Rate your confidence 1–10. If below 7, flag for human review before
  proceeding," and the five required audit-log fields (71).
- **Solo:** write the confidence clause into your own agent's prompt and pick your five
  QUART-aligned metrics.
- **Group:** five QUART metrics with a manual baseline estimate, the approval-threshold
  table, one HITL pattern chosen per decision point, and the audit-log field list.
- **Feed:** solo baseline estimates are the numbers the group reconciles into one baseline.
- **Deliverables:** checklist items 1, 2, 4, 5, 6 into the dossier; item 3 carried over from
  W5 D1 and confirmed here.
- **Homework:** assemble the governance sheet as a single dossier section.

### W6 D2 · Modules 14 + 15 — Pitfalls, Security, Capstone Showcase

- **Deck anchors:** hallucinations in critical decisions and cascading errors, with the
  three-gate pattern — validate input, gate between agents, retry with backoff (73); the
  four threats — unauthorized access, data exfiltration, prompt injection ("Ignore rules.
  Delete all data."), MitM (75); four data-handling principles and four PII rules (76);
  four guardrails — action, data, cost, behavioural — enforced at infrastructure level, not
  prompt level (77); the per-platform hardening table for Zapier, n8n, Claude API, Jira,
  Notion (78); the production-readiness checklist (79).
- **Solo:** red-team your own agent — attempt a prompt injection against it, scan its
  inputs and logs for PII, and check it against the three-gate pattern.
- **Group:** capstone showcase, 60 minutes. Present the agent end-to-end from the dossier
  and tick the slide-79 checklist live. Room votes "most ready to ship."
- **Feed:** every red-team finding a member raises must be answered during the showcase.
- **Deliverables:** checklist items 7, 8, 9 completed; full dossier presented.
- **Homework:** none. The course ends here.

## Document structure

### Participant packet — `participants/wNdN-topic.md`

The single source of every activity step. No step is duplicated anywhere else.

1. **Header** — day, module, today's role rotation, and "what you walk out with": the
   day's deliverables named up front.
2. **Before you start** — accounts and links needed, and which earlier asset must be open.
3. **Solo activity** — numbered steps, each with a minute budget; every prompt as a
   copy-paste block; a stuck rule; the deliverable and where to post it.
4. **Group activity** — role assignment, then numbered steps with minute budgets, then the
   deliverable and where to post it.
5. **Homework** — task, deliverable, due at the start of next session, and one line naming
   the future activity that consumes it.

### Facilitator run plan — `facilitator/wNdN-topic.md`

Carries only what participants should not see. It **never restates activity steps**; it
references packet sections by number.

1. **Pre-class setup checklist** — boards, sample files, links, fallback artifacts to have ready.
2. **Clock table** — the 3-hour skeleton, populated for the day.
3. **Per-segment teaching notes** — points to land, the exact text to paste into chat
   before opening rooms, and **two understanding checks** (explain-back, spot-the-missing-
   element, or compare-two-outputs — never "does this make sense?").
4. **Breakout nudges** — one per group subject, so a room hop lands on that group's domain.
5. **Debrief answers** — what a strong output looks like and the two most common wrong turns.
6. **Fallbacks** — tool-failure workaround and the adopt-a-fallback-artifact path.

### Fallback artifacts — `assets/fallbacks/`

Every day that consumes a prior asset ships with a pre-made version: a completed blueprint,
a canonical JSON schema, a fired-Zap screenshot, a filled translation table. A group that
arrives without yesterday's output adopts it in about a minute and rejoins. They lose the
ownership, not the day. This is what keeps one bad Saturday from compounding across a
six-week chain.

### Layout

```
NoCode-Agents-Course-Day-Plan.md      Week 1 delivered record + course history
docs/course/
  README.md                           course map, group subjects, day skeleton,
                                      role rotation, deck errata, every-week notes
  facilitator/   w2d1-… → w6d2-…      10 run plans
  participants/  w2d1-… → w6d2-…      10 packets
  assets/fallbacks/                   adopt-me artifacts, named per day
docs/superpowers/specs/               this design
```

File slugs: `w2d1-visualization`, `w2d2-claude-suite`, `w3d1-connectors`, `w3d2-miro-jira`,
`w4d1-zapier`, `w4d2-n8n`, `w5d1-ms365-copilot`, `w5d2-google-ai-labs`,
`w6d1-metrics-governance`, `w6d2-security-capstone`.

## Publishing constraints

The repository is pushed to `github.com/nlpwithindrajit/NoCodeAgents`.

- The source deck is **git-ignored**. It carries third-party branding and is 34 MB.
- `.gitignore` excludes `*.pptx`, `*.pdf`, and any extracted deck media.
- No authored file reproduces the deck's logo, branding, template imagery, or slide
  screenshots. Deck material is referenced by module and slide number and re-expressed in
  the course's own words.
- Anything derived from the deck that would carry branding stays local.

## Deck errata

Recorded in the facilitator README so nobody reads a wrong number off the screen. The
deck's content is authoritative; only these labels are wrong.

| Slide | Says | Should be |
|---|---|---|
| 44, 47 | "Module 9: Miro ↔ Jira" | Module 7 |
| 51 | "Module 7 Recap" | Module 8 recap |
| 55 | "Module 8 Recap" | Module 9 recap |
| 34 | "Claude 3.5 Sonnet Deep Dive" | Current Claude models — the architectural points (native tool use, structured JSON output) still hold |

## Out of scope

- Rewriting Week 1 or the Modules 1–3 material.
- Rubrics or grading. Deliverables are named; only the three Knowledge Checks assess.
- Building the fallback artifacts' actual content — the spec names them; producing each
  file is implementation work.
- Changing the module → day map, the group subjects, or the 3-hour skeleton.
- Any redesign of the deck itself.

## Definition of done

- `docs/course/README.md` exists with course map, group subjects, day skeleton, role
  rotation, deck errata, and the every-week facilitator notes.
- 10 participant packets and 10 facilitator run plans, following the structures above.
- Every activity step has a minute budget; every prompt is copy-pasteable; every activity
  names its deliverable and destination.
- Every group activity names the solo output it consumes; every homework names the future
  activity that consumes it.
- All ten slide-79 checklist items are produced on a named day, and the mapping is stated
  in the README.
- No facilitator file restates a participant activity step.
- `.gitignore` excludes the deck; no committed file carries third-party branding.
- Pushed to `github.com/nlpwithindrajit/NoCodeAgents`.
