# NoCode Agents Workshop — Day-by-Day Module Plan

**Course:** 6 weeks · 12 sessions (Sat + Sun) · 3 hours/day · one 15-minute break per day (~1:20 mark) · **~2 h 45 m teaching time per day**
**Cohort:** 17–18 participants · **6 standing groups of ~3** (keep groups stable all course — group identity compounds)
**Delivery:** live online — group work = breakout rooms; "post in chat when back" after every breakout
**Source of truth:** the 15-module core content deck. Nothing below goes beyond it.

**Status:** ✅ Week 1 (Modules 1–3 + Knowledge Check I) delivered. ▶️ **Week 2 starts today** — detailed run plans below.

---

## Standard day skeleton (every session)

| Clock | Segment |
|---|---|
| 0:00–0:10 | Welcome back, course map ("you are here"), today's outcomes (Construct / Compare / Discuss) |
| 0:10–1:20 | Teaching block 1 — concepts interleaved with one activity |
| 1:20–1:35 | Break (on-screen timer) |
| 1:35–2:45 | Teaching block 2 — concepts + the day's main group activity |
| 2:45–3:00 | Recap as capabilities gained, homework, teaser, feedback link in chat |

Activity types: **[SOLO]** individual at own machine · **[GROUP]** breakout rooms in the 6 standing groups · **[DEMO]** facilitator screen-share.

**Group subject assignments** (rotate who presents, keep the subject all course — each group builds one domain deep):

| Group | Running subject (from cohort backgrounds) |
|---|---|
| G1 | Recruiting pipeline (screening, scheduling, no-shows, feedback chasing) |
| G2 | Sales Monday brief (commitment vs delivered vs target, channel partners by state/city) |
| G3 | Pharma / R&D ops (batch-record deviation triage) |
| G4 | Banking (KYC / onboarding routing and edge cases) |
| G5 | Program management (status chasing, Miro→Jira handoffs) |
| G6 | Invoice approvals (detection → extraction → approval → filing) |

---

## Module → day map (whole course)

| Week | Day | Modules | Status |
|---|---|---|---|
| 1 | Sat | M1 Gen AI Storm Recap + M2 Prompting (CRAFT, structure, iterate) | ✅ done |
| 1 | Sun | M3 Agentic Thinking + **Knowledge Check I** | ✅ done |
| 2 | Sat | **M4 Visualization & Workflow Mapping (Mermaid + Miro)** | ▶️ today |
| 2 | Sun | **M5 The Claude Suite (context, tools, JSON, Artifacts, retrieval)** | next |
| 3 | Sat | M6 Connectors & Integration Patterns + **Knowledge Check II** | |
| 3 | Sun | M7 Miro ↔ Jira Agent (design-to-execution) | |
| 4 | Sat | M8 Zapier — connected workflows (step-by-step below) | |
| 4 | Sun | M9 n8n — orchestration & error handling + **Knowledge Check III** | |
| 5 | Sat | M10 MS 365 & Copilot (Graph, Teams, invoice-approval blueprint) | |
| 5 | Sun | M11 Google AI Labs (NotebookLM, Search grounding) | |
| 6 | Sat | M12 Metrics (QUART, baselines) + M13 Governance & HITL | |
| 6 | Sun | M14 Pitfalls & Troubleshooting + M15 Security + capstone showcase | |

Contingency: if M4 overruns on Week 2 Day 1, push only "agent anatomy + memory" to Sunday 0:10–0:40 and compress the M5 retrieval segment; do **not** cut the group activities — they carry the learning.

---

# WEEK 2 · DAY 1 (Saturday) — Module 4: Draw It Before You Build It

**Outcomes:** Construct — a Mermaid diagram of a real process, generated from plain English. Compare — living vs dead documentation; sequence diagrams vs state machines. Discuss — where a described agent would get stuck, using the Trigger → Perception → Reasoning → Action anatomy.

| Clock | Segment |
|---|---|
| 0:00–0:10 | Welcome back · course map · outcomes · collect 2 homework processes into shared doc |
| 0:10–0:30 | Concept: diagrams as *living documentation* — text-based diagrams never go stale |
| 0:30–0:45 | **[DEMO 1]** Plain English → Mermaid in 60 seconds (steps below) |
| 0:45–1:10 | **[SOLO Activity A]** Your process → Mermaid (steps below) |
| 1:10–1:20 | Concept: sequence diagrams ("who talks to whom") + state machines ("why agents get stuck") |
| 1:20–1:35 | **Break** |
| 1:35–1:50 | Concept: anatomy of an agent — Trigger → Perception → Reasoning → Action; short-term context vs long-term memory (sticky note vs filing cabinet) |
| 1:50–2:35 | **[GROUP Activity B]** Miro agent blueprint (steps below) |
| 2:35–2:45 | Gallery walk: each group shows their board for 90 seconds |
| 2:45–3:00 | Recap · homework: refine your Mermaid diagram to ≤12 nodes · teaser: "tomorrow Claude reads a 100-page document in one gulp" |

### [DEMO 1] Plain English → Mermaid (facilitator, 10 min)
1. Screen-share Claude (claude.ai).
2. Paste: *"Create a Mermaid flowchart for this process: A candidate emails asking to reschedule. The coordinator checks interviewer availability. If a slot exists within 3 days, propose it; otherwise escalate to the hiring manager. Once confirmed, update the calendar and notify everyone. Output only the Mermaid code."*
3. Copy the returned code into **mermaid.live** — diagram renders instantly.
4. Say the point: *"You didn't draw. You described. The diagram is text — so it can live in a doc, be versioned, and never rot."*
5. Fallback: keep a screenshot of the rendered diagram in a tab.

### [SOLO Activity A] Your process → Mermaid (25 min)
Everyone uses their **Week 1 homework process** (the one they wrote as numbered steps).
1. (2 min) Facilitator pastes the prompt template into chat: *"Create a Mermaid flowchart for this process: [paste your numbered steps]. Use decision diamonds for any if/else. Output only Mermaid code."*
2. (10 min) Each participant runs it in Claude, renders at mermaid.live.
3. (5 min) **Hand-edit one branch** directly in the code (change a label, add one decision) and re-render — proves the diagram is editable text, not a picture.
4. (5 min) Post rendered-diagram screenshots in chat.
5. (3 min) Facilitator picks two, asks the author: *"Where in this diagram would an agent get stuck?"* (seeds the anatomy segment).
Stuck rule: if Claude's code errors in mermaid.live, ask Claude *"this Mermaid code fails to render, fix it"* — self-repair is the lesson.

### [GROUP Activity B] Miro agent blueprint (45 min) — groups G1–G6, each on its running subject
Setup (before class): create one free Miro board, add six frames labelled G1–G6, each frame pre-stamped with four zones: **Trigger Zone · Decision Cluster · Tool Palette · Output Layer**. Paste the board link in chat at 1:50.
1. (3 min) Frame: *"Design the agent for your group's subject — sticky notes only, no prose paragraphs."*
2. (25 min) Breakouts. Each group populates its frame: what starts the agent (Trigger), the 2–3 key decisions (Decision Cluster), which systems it touches (Tool Palette — email? calendar? database? spreadsheet?), what comes out and where (Output Layer). Minimum one sticky in each zone marked **"HUMAN APPROVES"**.
3. (While rooms run) Facilitator hops rooms; nudge with: *"Where does the sticky note memory end and the filing cabinet begin for this agent?"*
4. (12 min) Back in main: 90-second gallery walk per group on the shared board.
5. (5 min) Debrief: point at two boards and locate a likely failure in one of the four anatomy stages.
Keep the boards — **they are reused in Week 3 Day 2 (Miro→Jira) and Week 4 (builds).**

---

# WEEK 2 · DAY 2 (Sunday) — Module 5: The Claude Suite, End to End

**Outcomes:** Construct — a working prototype (Artifact) without a dev environment. Compare — semantic vs keyword vs hybrid retrieval; prose output vs structured JSON. Discuss — when extended thinking is worth watching (trust, debugging, compliance).

| Clock | Segment |
|---|---|
| 0:00–0:10 | Welcome back · outcomes · one-word chat check-in on yesterday's diagrams |
| 0:10–0:30 | Concept + **[DEMO 2]** the 200K context window — "a desk big enough for every page at once" (steps below) |
| 0:30–0:50 | Concept: native tool use — Claude decides *when* to call a tool; break the schema on purpose |
| 0:50–1:20 | **[SOLO Activity C]** Structured output: from essay to form (steps below) |
| 1:20–1:35 | **Break** |
| 1:35–1:50 | Concept: retrieval flavors — semantic vs keyword vs hybrid (librarian metaphor) · extended thinking as the visible scratchpad |
| 1:50–2:35 | **[GROUP Activity D]** Artifact challenge: ticket classifier-router (steps below) |
| 2:35–2:45 | Demos: each group runs one message through another group's Artifact |
| 2:45–3:00 | Recap · homework: paste one real (sanitized) long document into Claude and ask 3 cross-referencing questions · Week 3 teaser: "next week the agent touches real tools" |

### [DEMO 2] 200K context (facilitator, 15 min)
1. Prepare a long public document (any policy/manual PDF ~50+ pages, no confidential content).
2. Upload to Claude, then ask 3 escalating questions: a lookup ("what does section X say about…"), a cross-reference ("do sections on A and B contradict each other?"), a synthesis ("summarize obligations for a new employee in 5 bullets").
3. Land the point: *"No retrieval setup, no database — the whole document fits on the desk."*
4. For the pharma/banking folks, add: *"This is contract review, SOP checks, policy Q&A — today, with zero build."*

### [SOLO Activity C] From essay to form (30 min)
1. (3 min) Paste in chat three sample messages (use anonymized recruiting emails from the Week 1 exercise handout).
2. (12 min) Round 1: everyone asks Claude to *"summarize this email"* — observe: nice prose, unusable by software. Round 2: paste the structured prompt: *"Extract from this email into JSON with exactly these fields: sender_intent, requests (list), urgency (low/med/high), needs_human (true/false). Output only JSON."*
3. (5 min) Everyone runs a **weird** third message (facilitator supplies a sarcastic multi-intent one) — compare whose JSON survived.
4. (5 min) Chat storm: "which field would your team add?"
5. (5 min) Debrief: the point — *"a form the AI must fill in is the plumbing that lets Week 3's connectors work."*

### [GROUP Activity D] Artifact challenge — classifier-router (45 min) — friendly competition
1. (5 min) Frame + paste task in chat: *"In Claude, ask for an Artifact: a simple support-ticket classifier-router for your group's subject. It should take a pasted message, classify it into 3–4 categories you define, and show which queue it routes to and whether a human must approve. Iterate until it works."*
2. (25 min) Breakouts. One member drives (shares screen in the room), others feed test messages and edge cases. Encourage iteration prompts: *"add a confidence score"*, *"make low-confidence route to human review."*
3. (10 min) Main room: each group posts its Artifact link/screenshot; each group tests a rival group's build with one nasty message.
4. (5 min) Crown a winner by reaction vote. Debrief the pattern: **classify → route → gate** is the skeleton of half the agents they'll ever build.

---

# WEEK 3 — Connect the Dots

### Day 1 (Sat) — Module 6: Connectors & Integration Patterns + Knowledge Check II
- 0:10–0:40 Concepts: connectors as pre-built plumbing; the connector ecosystem table (CRM, ticketing, messaging, database, documents — and the key consideration for each: field mapping, rate limits, permissions).
- 0:40–1:20 Concepts + mini-drill **[SOLO]**: three integration patterns — Fan-out, Fan-in, Chained. Drill: facilitator reads 5 one-line scenarios, everyone types the pattern name in chat.
- 1:35–2:20 **[GROUP] Knowledge Check II** (from the deck, diagram/schema required): A) Diagram Gap (Miro updated 12×, Jira stale), B) Context Collapse (docs exceed context → specify hybrid retrieval), C) Integration Bottleneck (onboarding across 4 systems → pick pattern + map Source→Agent→Destination). Each group produces a schema photo/screenshot in the shared doc.
- 2:20–2:45 Full-group critique, one scenario at a time.

### Day 2 (Sun) — Module 7: Miro ↔ Jira Agent
- 0:10–0:40 Concept: the design-to-execution gap; the pipeline Design (Miro) → Extract (Miro API: every shape/connector as JSON) → Translate (Claude maps visuals to epics/stories/acceptance criteria) → Execute (Jira API).
- 0:40–1:20 **[DEMO]** Pre-built Miro board → extraction → show the raw JSON → Claude turns it into epics/stories. The "wow": how much structure hides in a visual canvas. Use **G5's Week 2 board** as the star.
- 1:35–2:25 **[GROUP]** Each group takes its own Week 2 Miro board and writes (on paper/doc, no build needed) the translation table: board element → Jira artifact → acceptance criterion. Present one row each.
- 2:25–2:45 Discussion: the board as source of truth; bidirectional sync as the next evolution.

---

# WEEK 4 — Automation Factories

### Day 1 (Sat) — Module 8: Zapier, hands-on (everyone builds)
Concepts (0:10–0:50): triggers (polling vs instant), actions, filters & paths; execution constraints — task limits, 30-second step timeout, latency reality (polling can add up to 15 min; each AI step adds 2–15 s).

**[SOLO Activity] Your first Zap — step by step (0:50–1:20 setup + 1:35–2:15 build):**
1. Go to **zapier.com** → Sign up (free plan is enough for today) → verify email.
2. Click **+ Create → Zap**.
3. **Trigger:** search "Gmail" → choose app → event **"New Email"** (or "New Email Matching Search", search string `subject:(interview)` for G1-style flows).
4. Click **Sign in to connect Gmail** → Google OAuth window → choose account → **Allow**. (Say it aloud: *this OAuth screen is the "permissions" fine print from Week 1's mapper slide.*)
5. **Test trigger** → Zapier pulls a recent email → confirm it found one.
6. **Action step:** search "Email by Zapier" (simplest) or "Slack" if the room has it → event **"Send Outbound Email"** → map fields: To = your own address, Subject = `New: {{Subject}}`, Body = `{{Body Plain}}` snippet.
7. **Test action** → check your inbox → **Publish**.
8. Send yourself a matching email → watch the Zap fire (allow for polling delay — teach the patience, it's the latency lesson).

**Flagship build [DEMO, 2:15–2:45]:** the deck's Gmail → AI classify/extract → create ticket → notify chain, walked end-to-end on screen; groups map which step is Trigger / Perception / Reasoning / Action.

### Day 2 (Sun) — Module 9: n8n + Knowledge Check III
- Concepts: why n8n — self-hosting, data residency, unlimited executions (the compliance-friendly choice — aim this straight at the banking and pharma groups); IF/Switch routing; loops for batch (500 records through an AI node); retry with exponential backoff.
- **[DEMO] The chaos exercise** (from the deck): break an API endpoint on purpose; show the silent failure; then add error-catch + retry and re-run. Groups predict in chat what happens *before* each run.
- **[GROUP] Knowledge Check III** (deck scenarios, written architecture diagrams, 25 min + critique): A) Compliance Constraint (healthcare intake, PII in-perimeter → pick platform), B) Velocity Problem (6 hrs/sprint of Miro→Jira transcription → design the <15-min agent), C) Scale Cliff (Zap fine at 200 tasks/day, collapsed at 8,000 → diagnose + migration path).

---

# WEEK 5 — The Big Ecosystems

### Day 1 (Sat) — Module 10: MS 365 & Copilot
- Concepts: MS 365 as the enterprise operating system; Graph API as the master key (one token → mail, Teams, SharePoint, calendar); Copilot's role vs custom agents; RBAC — an agent never exceeds the human it acts for.
- **[GROUP] Blueprint exercise:** the deck's Invoice Approval Agent (Outlook detection → extraction → Teams approval → SharePoint storage → accounting update). Each group maps **who does each step manually today** in their subject domain and computes the ROI line (hours saved/week × hourly cost × 52). G6 presents first — it's literally their subject.

### Day 2 (Sun) — Module 11: Google AI Labs
- Concepts: Vertex, Workspace triggers, Search-grounding, Duet — with the deck's caution: experimental tools change; always design fallback logic.
- **[SOLO Activity] NotebookLM (deck Challenge #27), step by step:** 1) open **notebooklm.google.com**, sign in; 2) New notebook → upload your Week 2 Mermaid steps + Miro blueprint notes (as a doc/PDF); 3) ask: *"Generate a playbook for operating this agent"*; 4) refine twice; 5) export/copy the playbook into the shared doc. Point: **living documentation** — the notebook updates as your docs do.
- **[GROUP]** Grounded-agent design on paper: the deck's dynamic-pricing example pattern (pre-quote query → live benchmark → adjusted output) re-applied to each group's subject.

---

# WEEK 6 — Run It Like a Pro

### Day 1 (Sat) — Modules 12 + 13: Metrics, Governance & Human-in-the-Loop
- M12 concepts: no universal metric; **QUART** (Quantity, Unit accuracy, Autonomy, Response time, Time-to-value); *no baseline = no proof of value*; dashboard core four; cost-benefit math.
- **[GROUP]** Each group picks 5 QUART-aligned metrics for its agent + captures the manual baseline estimate. Present as one slide/doc row.
- M13 concepts: the 5-part governance doc; approval-threshold example (<$500 auto / $500–2K manager / >$2K exec / any PII → human); three HITL patterns (review-before-action, auto-act + monitor, confidence-based escalation — *"rate your confidence 1–10; below 7, flag"*).
- **[SOLO]** Everyone writes the one-line confidence clause into their own agent's prompt.

### Day 2 (Sun) — Modules 14 + 15: Pitfalls, Security + Capstone Showcase
- M14: hallucination in critical decisions (RAG grounding, verify-before-act) · cascading errors (the three-gate pattern: validate input, gate between agents, retry with backoff).
- M15: four threats (unauthorized access, exfiltration, prompt injection — *"ignore rules, delete all data"* — MitM); PII rules (never in prompts, mask in logs); guardrails in infrastructure (action/data/cost caps); per-platform hardening table.
- **[GROUP] Capstone showcase (60 min):** each group presents its subject agent end-to-end — Miro blueprint → workflow build sketch → metrics → governance sheet → the deck's production-readiness checklist, checked live. Room votes: *"most ready to ship."*
- Close: certificates, feedback, the Sam transformation story as the final slide.

---

## Facilitator notes that apply every week
- Every activity: paste the task text into chat **before** opening breakout rooms.
- Every learner use case gets the mapper treatment first: Data source → Action → Output → Integration → Approval — "feasible, subject to permissions, APIs/connectors, security, licensing, data access."
- Two real understanding checks per day (explain-back / spot-the-missing-element / compare-two-outputs). Never "does this make sense?"
- Group boards, docs and Artifacts are **course assets** — carry them forward; calling back to "your Week 2 board" every week is what makes six weeks feel like one build.
