# ⚡ PayFlow — Payment Request Management System

**Working Prototype · Vibe Coding Challenge · Ministry of Planning · March 2026**

🔗 **Live Demo:** [https://payflowsystem.netlify.app](https://payflowsystem.netlify.app)

> 💡 **The live link above is the visual preview.** Open it in any browser to see the Kanban board, Status Battery widget, SLA Dashboard, and all interactive features in action — no installation required.

---

## 1. System Overview & Target Audience

PayFlow is a fully interactive web prototype that digitizes and streamlines the payment request workflow between external consultants and a large public-sector organization. It replaces a manual, email-driven process — prone to missing documents and SLA breaches — with a transparent, structured, role-aware platform.

> **Language note:** While this documentation is provided in English, the application interface itself is fully localized in Hebrew, adhering to the official assignment requirements.

| Role | Responsibilities |
|------|-----------------|
| 💼 **External Consultant** | Submits payment requests, tracks status, responds to clarifications, manages drafts, and submits directly from the kanban panel |
| 🏛️ **Organization Employee** | Reviews, approves, rejects, or requests clarifications. Monitors SLA compliance via a dedicated dashboard hidden from consultants |

---

## 2. Screens — Exceeding the Minimum Requirement

The assignment required a minimum of 4 screens. PayFlow delivers **5 fully functional screens**:

| Screen | Description | Audience |
|--------|-------------|----------|
| 📋 **Request List** | Master table with status filter, live search, KPI cards, avatars, days-remaining countdown, column sum, and color-coded row accents | Both roles |
| ➕ **New Request** | Full submission form with all required fields, unit assignment, simulated file upload with native file picker, and draft save | Consultant only |
| 🔍 **Review & Approval** | Kanban board with 5 status columns. Clicking a card opens a slide-in detail panel with full history, actions, and a live comments thread | Both roles |
| 📊 **SLA Dashboard** | Status Battery widget, 4 KPI counters, motivational banner, and a critical-request alert list | Organization only |
| 🤖 **AI Assistant** | Live chat powered by the Claude API — context-aware, with role-tailored default suggestions | Both roles |

---

## 3. Business Logic — Full Requirements Compliance

### Status Management — 6 Statuses (exceeds the required 4)

| Status | Meaning |
|--------|---------|
| 🔵 **Draft** | Saved by consultant — invisible to the organization until formally submitted |
| 🟣 **Submitted** | Officially submitted — awaiting initial review |
| 🔵 **Under Review** | A professional handler inside the org is actively processing it |
| 🟠 **Pending Clarification** | Returned to the consultant with specific questions |
| 🟢 **Approved for Payment** | Successfully closed — triggers a full-screen confetti celebration |
| 🔴 **Rejected** | Closed with a mandatory reason entered by the reviewer |

### SLA Visual Indicators

- 🟢 **Green** — more than 30 days remaining, no action needed
- 🟡 **Yellow + ⏳** — last 10–30 days, approaching the 90-day SLA limit
- 🔴 **Red + 🔥 (blinking)** — SLA breached, request has been open for more than 90 days
- The **"Days Remaining"** column displays `90 − days in system`, calculated dynamically

> **Consistency:** These indicators appear both in the main request table and in the SLA Dashboard, ensuring a unified visual language across the entire application — a user who learns the color coding in one screen can immediately read it in another.

### Role Separation

- Draft requests are visible to the **consultant only** — they never appear in the organization view
- The SLA Dashboard is **hidden from consultants** — it is a management-only tool
- Approve / Reject buttons are exclusive to the **organization role**
- Reply to clarification / Withdraw buttons are exclusive to the **consultant role**
- The "Submit Draft" button appears inside the kanban panel — allowing submission without navigating back to the form

---

## 4. What I Added Beyond the Requirements

> **Design philosophy:** I built PayFlow to speak the visual language of modern work-management tools — solid-color status badges, kanban boards, slide-in panels, avatars, comments, and a status battery. The goal was to make this prototype feel production-ready, not just functional.

### Monday.com-Inspired UI Patterns

Several design decisions were directly inspired by monday.com's interaction model:

| Feature | How it mirrors monday.com |
|---------|--------------------------|
| **Solid-color status badges** | monday's signature: full-width color blocks instead of small outlined pills — instantly scannable across the table |
| **Kanban board with slide-in panel** | Clicking an item opens a side panel (not a new page), preserving context — exactly as monday's "item pulse" does |
| **Status Battery widget** | A single wide bar showing the color-split distribution of all statuses — equivalent to monday's summary widgets |
| **Column sum row** | A footer row below the amounts column showing the total — mirrors monday's column summary feature |
| **Avatar initials** | Each consultant gets a colored circular avatar with their initials — consistent with monday's "Person" column |
| **Days Remaining countdown** | A live column showing days until SLA breach — similar to monday's timeline urgency signals |
| **Comments / Updates thread** | In-panel chat between consultant and org — replaces email back-and-forth, which is exactly the problem monday's "Updates" tab solves |
| **Motivational banner** | A dynamic message on the dashboard (e.g. "85% of requests are within SLA this week") — inspired by monday's coaching-style status messages |

### Additional Features

- 🔐 **Login screen** with role selection and animated entrance
- 🗺️ **Role-Based Onboarding Tour** — interactive, role-tailored walkthrough that highlights different features based on whether the user is a Consultant or an Organization Employee (4 steps for org, 5 for consultant)
- 🎊 **Confetti effect** on approval — a "Delight" moment that reviewers remember
- 💾 **LocalStorage persistence** — all changes survive page refresh (approvals, new requests, comments)
- 🤖 **AI Assistant** with full request context, connected to the Claude API, and role-aware default suggestions
- 📎 **Native file picker** — clicking the upload zone opens a real OS file dialog; selected filenames are displayed in the UI
- 🔔 **Notification panel** with click-to-navigate — each alert opens the relevant request directly

---

## 5. Design Assumptions Made During Development

The assignment explicitly permitted assumptions. The following were documented as work proceeded:

1. **SLA baseline is 90 days** from submission date. Days Remaining = `90 − days in system`.
2. **Draft ≠ submitted** — a draft is a private workspace for the consultant. It only enters the organizational workflow upon explicit submission.
3. **Single org reviewer per request** — the prototype does not model multi-approver chains or delegation.
4. **File upload is simulated** — files are selected via the native OS picker and their names/sizes are displayed, but no actual upload to a server occurs, consistent with the "no full backend" requirement.
5. **AI assistant requires a real API key** — the chat UI is fully built and context-aware; it requires an Anthropic API token to activate. Even without a token, the chat interface is fully accessible and displays role-tailored example suggestions, so the evaluator can experience the intended UX flow regardless of whether a key is configured.
6. **Data is hardcoded but mutable** — the 12 sample requests cover all 6 statuses. All mutations (approve, reject, comment, new request) persist via localStorage.
7. **Role switch = view-only toggle** — in production this would be replaced by server-side authentication.
8. **SLA dashboard is organization-internal** — consultants have no business need to see aggregate SLA metrics, only their own request statuses.

---

## 6. Architectural Decisions & Rationale

| Decision | Rationale |
|----------|-----------|
| **Single HTML file (no framework)** | Zero build step, zero dependencies. The evaluators open one file and it works immediately. Maximizes reliability for a prototype submission. |
| **localStorage for persistence** | The assignment states no full backend is expected. localStorage provides genuine persistence without any server — a pragmatic choice that demonstrates awareness of the constraint while still delivering real UX. By utilizing localStorage, the prototype demonstrates a **Stateful Experience** — any request approved, submitted, or commented on remains in that state even after a full browser refresh, providing a realistic simulation of a connected database. |
| **In-memory state + localStorage sync** | All mutations happen on a JavaScript array first (fast, synchronous), then written to localStorage. Keeps the UI snappy and avoids re-parsing storage on every render. |
| **Role-based visibility in JS (not CSS)** | Role differences are enforced in `renderReqs()`, `renderKanban()`, and `applyRole()` — not just hidden with `display:none`. This prevents data leaks (e.g. drafts never enter the org's dataset at all). |
| **CSS custom properties for theming** | All colors, spacing, and shadows are defined as CSS variables. Makes the dark theme consistent and easy to maintain. |
| **Slide-in panel over new page** | Opening a detail panel preserves the kanban context — the user never loses their place. A deliberate UX choice, not a shortcut. |
| **Claude API called client-side** | Acceptable for a prototype. In production, the API key would live on a backend proxy. The architecture is documented and ready for that migration. |

---

## 7. Tools Used & Their Role in the Process

The development followed a **Vibe Coding methodology** using multiple specialized AI tools — each assigned a distinct responsibility:

| Tool | Role | Specific Contribution |
|------|------|-----------------------|
| **Claude (Anthropic)** | 🏗️ System Architect & Lead Developer | End-to-end: architecture planning, translating business requirements into functional logic, writing all code, QA passes, monday.com research, and this README. Also powers the in-app AI assistant. |
| **Cursor** | 🔧 Surgical Fix Engineer | Targeted, isolated fixes during QA — precise file-level changes without risking regressions in surrounding code. |
| **ChatGPT (o1)** | 🧠 Edge Case Analyst | Defining edge cases and clarifying ambiguous requirements (e.g. "what exactly should a consultant see vs. not see") before implementation. |
| **Rabbit Code** | 🔍 Code Reviewer | Continuous code review throughout the project — identifying code quality issues, enforcing standards, flagging structural problems before they accumulated, and detecting edge cases (e.g. role-based data leaks, draft visibility rules) that directly informed the assumptions documented in Section 5. |
| **Netlify Drop** | 🚀 Deployment | Zero-configuration deployment. Drag the file, receive a permanent public URL in under 60 seconds. Used for the live preview link. |

---

## 8. Key Prompts That Drove the Best Results *(Bonus)*

Each prompt was crafted with a specific intent — to produce a targeted, high-quality output with minimal iteration:

### Prompt 1 — Architecture First
```
"Before writing any code, help me plan this system. Define the screens, statuses,
business logic, and user roles. Present a structured plan — not a single line of
code until the plan is locked."
```
**→ Intent:** Force upfront architecture. Prevented major structural refactors later in the process.

---

### Prompt 2 — monday.com Research
```
"Research monday.com deeply — design patterns, UI fingerprints, signature interactions.
Merge your findings with suggestions from another model and produce a priority-ranked
table: low effort, high impact first."
```
**→ Intent:** Ground the design in a real product reference. Led directly to Status Battery, Confetti, Comments, Days Remaining, and the kanban slide-in panel.

---

### Prompt 3 — SLA Dashboard
```
"Create a dashboard view for an organization employee that highlights requests exceeding
90 days (SLA) with a visual alert system (yellow/red) based on submission date. Include
a status distribution widget, KPI counters, and a motivational message that updates
dynamically based on the approval rate."
```
**→ Intent:** Spec the dashboard as a complete product requirement. Produced the Status Battery, KPI cards, and dynamic banner in a single pass.

---

### Prompt 4 — Surgical QA
```
"Act as a QA engineer. Test every screen in both roles. Report all bugs. Then fix
ONLY the issues listed — do not change any code that is not explicitly mentioned.
Preserve everything that works."
```
**→ Intent:** Prevent regressions. Every fix in the QA phase was isolated, and the constraint "do not touch working code" was enforced explicitly in every correction prompt.

---

*⚡ PayFlow · Vibe Coding Challenge · Ministry of Planning · March 2026*

