---
theme: seriph
title: Spec-Driven Development
info: |
  ## Spec-Driven Development
  From vibe coding to specs: toolkits, GitHub Spec Kit, and a practical walkthrough.
class: text-center
drawings:
  persist: false
transition: slide-left
comark: true
duration: 35min
---

<div class="cover-art" aria-hidden="true">
  <!-- left: vibe coding chaos -->
  <div
    v-for="[text, color, x, y, rot] in [
      ['fix it', '#fde68a', 4, 8, -9], ['just vibes ✨', '#fbcfe8', 22, 4, 7], ['why is this broken??', '#bbf7d0', 8, 34, 5],
      ['try again', '#fde68a', 30, 26, -6], ['works on my machine', '#bfdbfe', 2, 64, -4], ['TODO ???', '#fbcfe8', 26, 72, 10],
      ['add login… again', '#bbf7d0', 14, 86, -8],
    ]"
    :key="text"
    class="note"
    :style="{ left: x + '%', top: y + '%', backgroundColor: color, transform: `rotate(${rot}deg)` }"
  >{{ text }}</div>
  <!-- right: a tidy spec on blueprint paper -->
  <div class="spec-sheet">
    <div class="opacity-90"># spec.md</div>
    <div>## Requirements</div>
    <div>- FR-001 The system SHALL …</div>
    <div>- FR-002 The system SHALL …</div>
    <div class="mt-2">#### Scenario</div>
    <div>- WHEN … THEN …</div>
    <div class="mt-2">- [x] T001  - [x] T002  - [ ] T003</div>
  </div>
</div>

<div class="title-band">

# Spec-Driven Development

From vibe coding to specs that agents can follow

<div class="mt-8 text-xl font-semibold">Alik Kurdyukov</div>
<div class="text-sm opacity-75">CTO, Passware, UnitedTraders</div>

</div>

<div class="absolute bottom-5 right-5 z-10 rounded-lg bg-white px-4 py-2 shadow-lg">
  <img src="./images/logo_transparent.png" alt="PyErevan" class="h-8" />
</div>

<style>
.slidev-layout.cover {
  /* chaos on the left, blueprint on the right */
  background:
    linear-gradient(rgba(255, 255, 255, 0.14) 1px, transparent 1px) 0 0 / 40px 40px,
    linear-gradient(90deg, rgba(255, 255, 255, 0.14) 1px, transparent 1px) 0 0 / 40px 40px,
    linear-gradient(100deg, #3b2a1e 0%, #3b2a1e 47%, #0b3a6f 53%, #0b3a6f 100%) !important;
  color: white;
  overflow: hidden;
}
.cover-art {
  position: absolute;
  inset: 0;
  pointer-events: none;
  /* hide the grid on the chaotic half */
  background: linear-gradient(100deg, #3b2a1e 0%, #3b2a1e 47%, transparent 53%);
}
.note {
  position: absolute;
  padding: 0.6rem 0.9rem;
  color: #3f3f46;
  font-family: 'Comic Sans MS', 'Marker Felt', cursive;
  font-size: 1rem;
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.45);
  opacity: 0.8;
}
.spec-sheet {
  position: absolute;
  right: 5%;
  top: 5%;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.85rem;
  line-height: 1.5;
  text-align: left;
  color: #93c5fd;
  opacity: 0.55;
}
.title-band {
  position: relative;
  z-index: 10;
  padding: 1.5rem 2rem;
  border-radius: 12px;
  background: rgba(15, 15, 25, 0.72);
  backdrop-filter: blur(3px);
}
.title-band h1 {
  color: white;
}
</style>

<!--
Opening line / hook goes here.
-->

---
layout: two-cols
layoutClass: gap-12
---

# Agenda

1. About me
2. Vibe coding problems
3. Spec-Driven as remediation
4. Toolkits available
5. Spec Kit introduction and overview
6. Spec Kit steps 0–7

::right::

<div class="mt-16"></div>

7. Practical example: **jira-mirror**
8. Adaptations
9. Extensions
10. Presets
11. Workflows

---
layout: intro
---

<div grid="~ cols-[2fr_1fr] gap-10" class="items-center">

<div>

# About me

- Alik Kurdyukov, CTO, Passware, UnitedTraders
- Digital Forensics, market trading platforms, teams consulting
- AI-development optimist, read-only softwatedeveloper

<div class="mt-8 flex items-center gap-2">
  <carbon:logo-github />
  <a href="https://github.com/akurdyukov/" target="_blank">github.com/akurdyukov</a>
</div>

</div>

<img src="./picture.jpg" alt="Alik Kurdyukov" class="rounded-full w-64 h-64 object-cover shadow-xl" />

</div>

---
layout: section
---

<div class="vibes" aria-hidden="true">
  <span
    v-for="[emoji, x, y, delay, size] in [
      ['😎', 8, 14, 0, 4], ['🎧', 84, 12, 1.2, 3.5], ['🌴', 6, 70, 0.6, 5], ['✨', 30, 8, 2, 2.5],
      ['🤙', 90, 64, 0.3, 4], ['🍕', 70, 82, 1.6, 3], ['🔥', 20, 86, 2.4, 3], ['🚀', 62, 10, 0.9, 3.5],
      ['☕', 46, 88, 1.9, 2.5], ['🎸', 92, 36, 2.7, 3], ['🦄', 14, 42, 1.4, 3], ['🌈', 76, 46, 0.5, 2.5],
    ]"
    :key="emoji"
    class="vibe"
    :style="{ left: x + '%', top: y + '%', animationDelay: delay + 's', fontSize: size + 'rem' }"
  >{{ emoji }}</span>
</div>

<div class="relative z-10">

# Vibe coding

<div class="mt-2 text-2xl opacity-80">Just vibes. No specs. 🤙</div>

</div>

<style>
.slidev-layout.section {
  background: linear-gradient(160deg, #2b1055 0%, #7597de 45%, #ff7eb3 75%, #ffb86c 100%) !important;
  color: white;
  overflow: hidden;
}
.slidev-layout.section h1 {
  color: white;
  text-shadow: 0 4px 24px rgba(43, 16, 85, 0.6);
}
.vibes {
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.vibe {
  position: absolute;
  opacity: 0.85;
  animation: vibe-float 4s ease-in-out infinite;
}
@keyframes vibe-float {
  0%, 100% { transform: translateY(0) rotate(-8deg); }
  50% { transform: translateY(-18px) rotate(8deg); }
}
@media (prefers-reduced-motion: reduce) {
  .vibe { animation: none; }
}
</style>

---

# It works!

<span class="opacity-60">Vibe coding really does deliver</span>

<div grid="~ cols-3 gap-6" class="mt-10">

<div class="rounded-lg border border-primary/30 bg-primary/10 p-5">
  <carbon:checkmark-outline class="text-4xl text-primary" />
  <div class="mt-3 text-xl font-semibold">Most of the time</div>
  <div class="mt-2 text-sm opacity-75">Describe what you want, get working code</div>
</div>

<div class="rounded-lg border border-primary/30 bg-primary/10 p-5">
  <carbon:currency-dollar class="text-4xl text-primary" />
  <div class="mt-3 text-xl font-semibold">With cheaper models</div>
  <div class="mt-2 text-sm opacity-75">DeepSeek, GLM and others are good enough</div>
</div>

<div class="rounded-lg border border-primary/30 bg-primary/10 p-5">
  <carbon:education class="text-4xl text-primary" />
  <div class="mt-3 text-xl font-semibold">Without deep tech knowledge</div>
  <div class="mt-2 text-sm opacity-75">You can still build something useful</div>
</div>

</div>

<div v-click class="mt-10 text-center text-xl opacity-80">…until it doesn't →</div>

---
layout: two-cols
layoutClass: gap-8
---

# Result deviation

<div class="text-sm">

- Vibe coding: prompt → code → prompt → code…
- The conversation becomes the only "spec"
- The longer the session, the worse the model recalls early decisions
- Requirements drift, decisions get lost, the agent contradicts itself

</div>

::right::

<img src="./diagrams/vibe-coding-lifecycle.svg" alt="Vibe coding lifecycle: deviation shrinks over iterations, then jumps at iteration n" class="h-full max-h-[440px] mx-auto bg-white rounded p-2" />

---

# Architecture is a mess

<span class="opacity-60">Every prompt is solved locally; nobody designs the whole</span>

<div grid="~ cols-[3fr_2fr] gap-8" class="mt-6">

<div grid="~ cols-2 gap-4">

<div class="rounded-lg border border-red-400/30 bg-red-400/10 p-4">
  <carbon:copy class="text-2xl text-red-400" />
  <div class="mt-2 font-semibold">Duplication</div>
  <div class="text-sm opacity-75">The same logic written three times, slightly differently</div>
</div>

<div class="rounded-lg border border-red-400/30 bg-red-400/10 p-4">
  <carbon:shuffle class="text-2xl text-red-400" />
  <div class="mt-2 font-semibold">Inconsistent patterns</div>
  <div class="text-sm opacity-75">Each feature with its own style, libraries and error handling</div>
</div>

<div class="rounded-lg border border-red-400/30 bg-red-400/10 p-4">
  <carbon:tree-view-alt class="text-2xl text-red-400" />
  <div class="mt-2 font-semibold">No boundaries</div>
  <div class="text-sm opacity-75">UI talks to the database, everything depends on everything</div>
</div>

<div class="rounded-lg border border-red-400/30 bg-red-400/10 p-4">
  <carbon:trash-can class="text-2xl text-red-400" />
  <div class="mt-2 font-semibold">Dead code</div>
  <div class="text-sm opacity-75">Abandoned attempts stay in the codebase</div>
</div>

</div>

<div class="text-sm">

**Why it happens**

- The agent optimizes for *"make this prompt work"*
- Architecture decisions are never written down
- Each session rediscovers the codebase from scratch
- Fixes patch symptoms instead of the design
- Nobody, human or agent, holds the whole picture

</div>

</div>

<div v-click class="mt-6 text-center text-lg opacity-80">The code works today; it can't be changed tomorrow</div>

<!--
TODO: a concrete example from a vibe-coded project.
-->

---
layout: section
---

<div class="specs" aria-hidden="true">
  <div v-for="row in ['top', 'bottom']" :key="row" class="spec-row" :class="row">
    <span v-for="emoji in ['📋', '📐', '📝', '✅', '🗂️', '📏', '🧭', '🔍', '📋', '📐', '📝', '✅']" class="spec-item">{{ emoji }}</span>
  </div>
  <div class="stamp">APPROVED ✓</div>
</div>

<div class="relative z-10">

# Spec-Driven as remediation

<div class="mt-2 text-2xl opacity-80">Fewer vibes. More specs. 📋</div>

</div>

<style>
.slidev-layout.section {
  background-color: #0b3a6f !important;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.18) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.18) 1px, transparent 1px),
    linear-gradient(rgba(255, 255, 255, 0.07) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.07) 1px, transparent 1px) !important;
  background-size: 80px 80px, 80px 80px, 16px 16px, 16px 16px !important;
  color: white;
  overflow: hidden;
}
.slidev-layout.section h1 {
  color: white;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  letter-spacing: -0.02em;
}
.specs {
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.spec-row {
  position: absolute;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-evenly;
  font-size: 2.25rem;
}
.spec-row.top { top: 7%; }
.spec-row.bottom { bottom: 7%; }
.spec-item {
  opacity: 0.85;
}
.stamp {
  position: absolute;
  right: 7%;
  top: 22%;
  padding: 0.3rem 1rem;
  border: 4px solid #4ade80;
  border-radius: 6px;
  color: #4ade80;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.6rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  transform: rotate(12deg);
  opacity: 0.85;
}
</style>

---

# Spec-Driven Development

<img src="./diagrams/spec-driven-development.svg" alt="Spec-driven development: what, how, task and build phases, each reviewed by a human; intent alignment rises step by step" class="max-h-[420px] mx-auto bg-white rounded p-2" />

---

# Principles

- The spec is the source of truth, not the chat history
- Intent → spec → plan → tasks → code
- Artifacts live in the repo, versioned and reviewable
- Every step starts with a fresh, focused context (toolkit job)
- Humans review the what and why; agents handle the how

---

# Toolkits available

<div grid="~ cols-2 gap-6" class="mt-6">

<div>

- **[OpenSpec](https://github.com/Fission-AI/OpenSpec)**<br><span class="text-sm opacity-60">github.com/Fission-AI/OpenSpec</span>
- **[Amazon Kiro](https://kiro.dev)**<br><span class="text-sm opacity-60">kiro.dev</span>
- **[BMAD](https://github.com/bmad-code-org/BMAD-METHOD)** (with roles!)<br><span class="text-sm opacity-60">github.com/bmad-code-org/BMAD-METHOD</span>

</div>

<div>

- **[GSD](https://github.com/open-gsd/gsd-core)** (Get Shit Done)<br><span class="text-sm opacity-60">github.com/open-gsd/gsd-core</span>
- **[Superpowers](https://github.com/obra/superpowers)** (not quite)<br><span class="text-sm opacity-60">github.com/obra/superpowers</span>
- **[GitHub Spec Kit](https://github.com/github/spec-kit)**<br><span class="text-sm opacity-60">github.com/github/spec-kit</span>

</div>

</div>

---

# OpenSpec

<span class="opacity-60">Fluid not rigid · iterative not waterfall · built for brownfield</span>

<div grid="~ cols-[3fr_2fr] gap-8" class="mt-4 text-sm">

<div>

**Flow:** `explore` → `propose` → `apply` → `archive`

- Every change gets its own folder `openspec/changes/<name>/`
  - `proposal.md`: why and what changes
  - `specs/`: requirement deltas (ADDED / MODIFIED) with WHEN / THEN scenarios
  - `design.md`, `tasks.md`
- `archive` merges the deltas into `openspec/specs/`, the living source of truth
- Installed as skills for 30+ coding agents
- *Stores* (beta): specs in a separate repo, shared across teams

</div>

<div>

**👍 Good**
- Lightweight, no hard phase gates
- Specs describe *changes*, which fits existing code
- Works with any agent

**👎 Watch out**
- Little guidance: discipline is on you
- Fewer checks than Spec Kit or BMAD

</div>

</div>

---

# Amazon Kiro

<span class="opacity-60">AWS agentic IDE (also CLI, Web, Mobile) with specs built in</span>

<div grid="~ cols-[3fr_2fr] gap-8" class="mt-4 text-sm">

<div>

**Flow:** `requirements.md` → `design.md` → `tasks.md`

- Requirements as user stories with **EARS** acceptance criteria<br>
  <span class="opacity-60">WHEN &lt;condition&gt; THE SYSTEM SHALL &lt;behavior&gt;</span>
- Design: architecture, sequence diagrams, error handling, testing
- Tasks run in parallel *waves*, based on a dependency graph
- Spec types: Feature (requirements-first or design-first), Bugfix, Quick Spec (no approval gates)
- Steering files and hooks for project rules and automation

</div>

<div>

**👍 Good**
- Polished, everything in one place
- Built-in review UI with inline comments
- Low barrier: no setup

**👎 Watch out**
- Locked into Kiro's own tools
- Paid subscription
- Templates are Kiro's, not yours

</div>

</div>

---

# BMAD

<span class="opacity-60">"Agile AI-Driven Development": an agile team, played by agents</span>

<div grid="~ cols-[3fr_2fr] gap-8" class="mt-4 text-sm">

<div>

| Role | Owns |
| --- | --- |
| 🔎 **Mary**, Analyst | brainstorming, research, brief |
| 📋 **John**, Product Manager | PRD, requirements |
| 🎟️ **Sofia**, Product Owner | epics, tickets, backlog |
| 🏛️ **Winston**, Architect | architecture, ADRs, API design |
| 🎨 **Sally**, UX Designer | UX strategy and design |
| 💻 **Amelia**, Developer | build, code review, tests, retro |

<div class="mt-2 opacity-70">Process scales to the task: small changes go straight to build, big ones get the full planning path.</div>

</div>

<div>

**👍 Good**
- Closest to a real team process
- Covers product and business, not only code
- Strong for large greenfield products

**👎 Watch out**
- Heavy: many documents and roles
- Steep learning curve
- v6.12 is stable; v7 is a fast-moving alpha

</div>

</div>

---

# GSD (Get Shit Done)

<span class="opacity-60">Context engineering + spec-driven development, now "GSD Core"</span>

<div grid="~ cols-[3fr_2fr] gap-8" class="mt-4 text-sm">

<div>

**Loop per phase:** Discuss → Plan → Execute → Verify → Ship

- Built directly against **context rot**
- Heavy work (research, planning, execution) runs in fresh subagents with a clean context
- The main session stays lean
- Plans run in parallel waves
- `STATE.md` and `CONTEXT.md` keep state across sessions
- Start with `/gsd-new-project` (greenfield) or `/gsd-onboard` (existing code)

</div>

<div>

**👍 Good**
- Tackles context rot head-on
- Built-in verify step before "done"
- Works with many agents

**👎 Watch out**
- Many subagents means many tokens
- The project has moved repos twice

</div>

</div>

---

# Superpowers

<span class="opacity-60">Not quite Spec-Driven: a skills library by Jesse Vincent (Prime Radiant)</span>

<div grid="~ cols-[3fr_2fr] gap-8" class="mt-4 text-sm">

<div>

**Flow (skills trigger automatically):**

brainstorming → git worktree → writing-plans → subagent-driven development → TDD → code review → finish branch

- Asks what you *really* want before coding, then writes a design doc
- Plans in 2–5 minute tasks with exact files and verification steps
- A fresh subagent per task, with a review after each one
- Also: systematic debugging, verification before completion

</div>

<div>

**Why "not quite"**
- The spec is a one-off design doc for a single change
- No living spec as the long-term source of truth
- Its focus is engineering discipline, not the spec lifecycle

**👍 Good**
- Zero ceremony, works out of the box
- Strong TDD and review habits

</div>

</div>

---

# GitHub Spec Kit

- Open source toolkit from GitHub
- Agent-agnostic: Claude Code, Copilot, Gemini, Cursor…
- The focus of the rest of this talk

---
layout: section
---

<div class="speckit-bg" aria-hidden="true">
  <span
    v-for="[cmd, x, y] in [
      ['/speckit.constitution', 4, 10], ['/speckit.specify', 62, 6], ['/speckit.clarify', 70, 30],
      ['/speckit.plan', 6, 34], ['/speckit.tasks', 8, 66], ['/speckit.implement', 58, 72],
      ['/speckit.converge', 30, 88], ['specify init', 74, 52], ['$ git checkout -b 001-feature', 22, 20],
    ]"
    :key="cmd"
    class="cmd"
    :style="{ left: x + '%', top: y + '%' }"
  >{{ cmd }}</span>
</div>

<div class="relative z-10">

# Spec Kit

<div class="mt-2 text-2xl opacity-80">Introduction and overview</div>

</div>

<style>
.slidev-layout.section {
  background-color: #0d1117 !important;
  background-image:
    radial-gradient(circle at 50% 50%, rgba(63, 185, 80, 0.18), transparent 60%),
    radial-gradient(rgba(255, 255, 255, 0.12) 1px, transparent 1px) !important;
  background-size: 100% 100%, 24px 24px !important;
  color: #e6edf3;
  overflow: hidden;
}
.slidev-layout.section h1 {
  color: white;
}
.speckit-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.cmd {
  position: absolute;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.1rem;
  color: #3fb950;
  opacity: 0.35;
  white-space: nowrap;
}
</style>

---

# Spec Kit overview

<div class="flex items-center gap-2 my-6">
  <!-- step 0: once per project -->
  <div class="w-[17%] shrink-0">
    <div class="text-[0.6rem] uppercase tracking-wider opacity-60 mb-1 text-center whitespace-nowrap">once per project</div>
    <div class="chip"><div class="num">0</div><div class="name">constitution</div></div>
  </div>
  <carbon:arrow-right class="shrink-0 opacity-50" />
  <!-- steps 1–7: a loop repeated for every feature -->
  <div class="flex-1 min-w-0 rounded-xl border-2 border-dashed border-primary/50 p-3">
    <div class="flex items-center gap-1 text-[0.6rem] uppercase tracking-wider opacity-60 mb-2">
      <carbon:renew class="text-xs" /> for every feature · <span class="normal-case font-mono">specs/NNN-feature/</span>
    </div>
    <div class="loop">
      <!-- row 1, left to right -->
      <div class="chip"><div class="num">1</div><div class="name">specify</div></div>
      <carbon:arrow-right class="arrow" />
      <div class="chip opt"><div class="num">2</div><div class="name">clarify</div><div class="tag">optional</div></div>
      <carbon:arrow-right class="arrow" />
      <div class="chip"><div class="num">3</div><div class="name">plan</div></div>
      <carbon:arrow-right class="arrow" />
      <div class="chip"><div class="num">4</div><div class="name">tasks</div></div>
      <!-- turn: up on the left (back to specify), down on the right -->
      <carbon:arrow-up class="arrow mx-auto" />
      <div /><div /><div /><div /><div />
      <carbon:arrow-down class="arrow mx-auto" />
      <!-- row 2, right to left -->
      <div class="chip next"><carbon:renew class="text-xl mx-auto" /><div class="name">next feature</div></div>
      <carbon:arrow-left class="arrow" />
      <div class="chip"><div class="num">7</div><div class="name">converge</div></div>
      <carbon:arrow-left class="arrow" />
      <div class="chip"><div class="num">6</div><div class="name">implement</div></div>
      <carbon:arrow-left class="arrow" />
      <div class="chip opt"><div class="num">5</div><div class="name">analyze</div><div class="tag">optional</div></div>
    </div>
  </div>
</div>

<style>
.loop {
  display: grid;
  grid-template-columns: 1fr auto 1fr auto 1fr auto 1fr;
  align-items: center;
  gap: 0.25rem 0.4rem;
}
.chip {
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 4.2rem;
  padding: 0.4rem 0.3rem;
  text-align: center;
  border-radius: 6px;
  border: 1px solid rgb(var(--slidev-theme-primary-rgb, 94 129 148) / 0.4);
  background: rgb(var(--slidev-theme-primary-rgb, 94 129 148) / 0.1);
}
.chip .num { font-size: 1.6rem; font-weight: 700; line-height: 1; }
.chip .name { font-size: 1.05rem; margin-top: 0.2rem; white-space: nowrap; }
.chip .tag { font-size: 0.6rem; text-transform: uppercase; letter-spacing: 0.08em; opacity: 0.7; }
.chip.opt { border-style: dashed; background: transparent; opacity: 0.75; }
.chip.next { border-style: dashed; background: transparent; opacity: 0.6; }
.arrow { opacity: 0.5; }
</style>

- `specify` CLI bootstraps the project
- Slash commands drive each step
- Artifacts: `.specify/memory/constitution.md`, `specs/NNN-feature/…`
- Technically it's skills + scripts + templates

---

# Step 0: constitution

**Read it**

- Create once in a lifetime, updated when changed
- Project-wide principles and non-negotiables
- Applies to every feature that follows
- Generated, but **you** must read and own it
- Can be derived from the code for a brown-field

---

# Step 1: specify

**Read it**

- The *what* and *why*, not the *how*
- User stories, acceptance criteria, requirements
- Produces `spec.md`, which you read before moving on

---

# Step 2: clarify

**Answer questions** <span class="ml-2 px-2 py-0.5 rounded border border-dashed border-current text-xs uppercase tracking-wider opacity-70">optional</span>

- The agent finds gaps and ambiguities in the spec
- Asks targeted questions
- Your answers are written back into the spec

---

# Step 3: plan

- Now the *how*: tech stack, architecture, data model
- Checked against the constitution
- Produces `plan.md` plus supporting docs (research, data model, contracts)

---

# Step 4: tasks

- The plan is broken into small, ordered, testable tasks
- Marks tasks that can run in parallel
- Produces `tasks.md`

---

# Step 5: analyze

**Fix before you build** <span class="ml-2 px-2 py-0.5 rounded border border-dashed border-current text-xs uppercase tracking-wider opacity-70">optional</span>

- Cross-checks `spec.md`, `plan.md` and `tasks.md` against each other and the constitution
- Finds duplicates, ambiguities, gaps (requirements with no task) and contradictions
- **Read-only**: a severity-graded report with coverage %, it never edits files
- Constitution conflicts are always CRITICAL: resolve them before implementing

<!--
Six detection passes: duplication, ambiguity, underspecification, constitution alignment, coverage gaps, inconsistency.
Up to 50 findings; offers remediation edits but only applies them after you approve.
Analyze checks the documents before coding; converge (step 7) checks the code after.
-->

---

# Step 6: implement

- The agent works through `tasks.md`
- Each task has its spec and plan as context
- Tests and checkpoints along the way

---

# Step 7: converge

<span class="opacity-60">Check the code against the spec, then add what's missing as new tasks</span>

<div grid="~ cols-[1fr_1fr] gap-8" class="mt-4 text-sm">

<div>

- Reads `spec.md`, `plan.md`, `tasks.md` and the constitution
- Checks **every** requirement and task, even the ticked ones: *"completion claims are not evidence"*
- Never touches code, spec or plan; it only **appends** a `Phase N: Convergence` section to `tasks.md`

| Gap type | Meaning |
| --- | --- |
| `missing` | not built at all |
| `partial` | built, but doesn't fully meet it |
| `contradicts` | conflicts with spec or constitution |
| `unrequested` | built, but nobody asked for it |

</div>

<div>

**The loop**

```text
/speckit.implement → /speckit.converge
        ↑                    │
        └──── tasks added ───┘
until: ✅ Converged
```

**Appended task, traced to its source**

```md
## Phase 7: Convergence
- [ ] T042 Validate empty titles per FR-003 (partial)
- [ ] T043 Remove CSV export per US2/AC1 (unrequested)
```

<div class="mt-2 opacity-70">Severity: constitution violations first, then CRITICAL → LOW</div>

</div>

</div>

<!--
Not a diff tool: no git, no history; it assesses the current state of the code against the artifacts.
Each pass should find fewer items; repeat implement + converge until it reports "Converged".
When converged, tasks.md is left byte-for-byte unchanged.
-->

---

# Typical project structure

<span class="opacity-60">Every step leaves a file behind: the spec lives next to the code</span>

<div grid="~ cols-[1fr_1fr] gap-8" class="mt-4 text-sm">

<div>

**Project-wide**, set up by `specify init`

```text
my-project/
├── .claude/skills/       agent commands
├── .specify/
│   ├── memory/
│   │   └── constitution.md   ← step 0
│   ├── templates/        spec, plan, tasks…
│   │   └── overrides/    your one-off tweaks
│   ├── scripts/          helper scripts
│   ├── extensions/       e.g. git
│   └── presets/
├── specs/                one folder per feature
└── src/                  your code   ← step 6
```

</div>

<div>

**Per feature**, one folder per branch

```text
specs/001-photo-albums/
├── spec.md          ← 1 specify, 2 clarify
├── checklists/      ← requirement checklists
├── plan.md          ← 3 plan
├── research.md      ← 3 plan: open questions
├── data-model.md    ← 3 plan: entities
├── contracts/       ← 3 plan: API contracts
├── quickstart.md    ← 3 plan: how to verify
└── tasks.md         ← 4 tasks, 7 converge
```

- All plain Markdown: reviewed in PRs like code
- The next feature gets `specs/002-…`

</div>

</div>

<!--
The agent folder depends on the integration: .claude/ for Claude Code, .github/ for Copilot, .agents/ for others.
Checklists come from the optional /speckit.checklist step; /speckit.analyze checks consistency across spec, plan and tasks.
Feature folders are numbered: sequential (001-…) by default, timestamps if configured in the git extension.
-->

---

# Copied, but not forked

<span class="opacity-60">Spec Kit copies its files into your repo, and <code>specify</code> keeps them up to date</span>

<div grid="~ cols-[1fr_1fr] gap-8" class="mt-4 text-sm">

<div>

```text
.claude/skills/          ← managed: agent commands
.specify/
  scripts/               ← managed
  templates/             ← managed
  extensions/            ← managed
  memory/constitution.md ← yours
specs/001-feature/       ← yours
  spec.md  plan.md  tasks.md
```

- Everything is plain files: read them, commit them, review them
- **Managed** files are refreshed on upgrade
- **Your** files are never touched: specs, plans, tasks, constitution, code

</div>

<div>

```bash
# 1. upgrade the CLI
specify self upgrade

# 2. refresh the project files
specify integration upgrade claude
specify extension update

# what's installed, what changed?
specify integration status
```

- Upgrades track a manifest of what was installed
- If you edited a managed file, the upgrade **stops** instead of overwriting it, unless you pass `--force`
- Want permanent changes? Use a **preset** or a **project-local override**, not edits to managed files

</div>

</div>

<!--
Fallback: `specify init --here --force --integration <agent>`, an escape hatch without the manifest checks.
The `specs/` folder is excluded from template packages and is never modified by upgrades.
-->

---
layout: section
---

# Practical example

jira-mirror

<div class="mt-4 flex flex-col items-center gap-3">
  <img src="./images/jira-mirror-qr.svg" alt="QR code linking to github.com/akurdyukov/jira-mirror" class="w-64 h-64 bg-white rounded-lg p-2" />
  <div class="flex items-center gap-2 text-lg">
    <carbon:logo-github />
    <a href="https://github.com/akurdyukov/jira-mirror" target="_blank">github.com/akurdyukov/jira-mirror</a>
  </div>
</div>

---

<div class="idea-panel">

# jira-mirror: the idea

- Problem: there's a Jira board in VPN-locked Jira DC instance. External customer want to track team progress on their tasks using familiar interface.
- Solution: create readonly static site to replicate look-n-feel of a Jira board without touching a code by hand.

</div>

<style>
/* jira-mirror screenshot stays visible; only the text panel is dark */
.slidev-layout.default {
  background:
    linear-gradient(rgba(15, 15, 25, 0.15), rgba(15, 15, 25, 0.3)),
    url('./images/jira-mirror-screenshot.jpg') center / cover no-repeat !important;
}
.idea-panel {
  max-width: 55%;
  padding: 1.25rem 1.75rem;
  border-radius: 12px;
  background: rgba(15, 15, 25, 0.85);
  backdrop-filter: blur(4px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
  color: white;
}
.idea-panel h1 {
  color: white;
}
</style>

---

# jira-mirror · constitution

<div class="mt-4 flex items-center gap-4 text-sm">

<div class="w-[34%] shrink-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">One sentence in</div>
  <div class="rounded-lg bg-[#0d1117] text-[#e6edf3] p-4 font-mono leading-relaxed shadow-lg">
    <span class="text-[#3fb950]">/speckit-constitution</span>
    Jira Mirror is a tool to create
    <span class="hl hl-a">static readonly copy</span>
    on exisiting
    <span class="hl hl-b">Jira DC board</span>.
    Should be <span class="hl hl-c">self consistent</span>.
    Use <span class="hl hl-d">React and Vite</span>.
  </div>
</div>

<div class="flex flex-col items-center shrink-0 opacity-70">
  <carbon:arrow-right class="text-4xl" />
</div>

<div class="flex-1 min-w-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">154 lines out: <code>.specify/memory/constitution.md</code> v1.0.0</div>
  <div class="rounded-lg border border-primary/30 bg-primary/5 p-4 leading-snug">
    <div class="font-semibold mb-1">Core principles</div>
    <div><span class="dot dot-a" /> <b>I. Read-Only Fidelity</b>: no writes back to Jira</div>
    <div><span class="dot dot-a" /> <b>II. Static-First Delivery</b>: any static host, no server</div>
    <div><span class="dot dot-none" /> <b>III. TypeScript Strictness</b> <span class="opacity-60">(NON-NEGOTIABLE)</span></div>
    <div><span class="dot dot-b" /> <b>IV. No Secrets in the Bundle</b>: CI fails on secrets in <code>dist/</code></div>
    <div><span class="dot dot-c" /> <b>V. Build-Time Snapshot Pipeline</b>: deterministic, fetch ≠ render</div>
    <div class="font-semibold mt-3 mb-1">Stack &amp; quality gates</div>
    <div><span class="dot dot-d" /> TypeScript, React, Vite, ESM</div>
    <div><span class="dot dot-none" /> <code>tsc --noEmit</code>, ESLint, <code>vite build</code>, secret scan on every PR</div>
  </div>
</div>

</div>

<div v-click class="mt-5 text-center opacity-80">

The agent filled the gaps on its own: strict TypeScript, a secret scan, quality gates. **Step 0: read it.**

</div>

<style>
.hl { border-radius: 4px; padding: 0 3px; }
.hl-a { background: rgba(59, 130, 246, 0.35); }
.hl-b { background: rgba(239, 68, 68, 0.35); }
.hl-c { background: rgba(234, 179, 8, 0.35); }
.hl-d { background: rgba(34, 197, 94, 0.35); }
.dot { display: inline-block; width: 0.6rem; height: 0.6rem; border-radius: 9999px; margin-right: 0.25rem; }
.dot-a { background: rgb(59, 130, 246); }
.dot-b { background: rgb(239, 68, 68); }
.dot-c { background: rgb(234, 179, 8); }
.dot-d { background: rgb(34, 197, 94); }
.dot-none { border: 1px solid currentColor; opacity: 0.5; }
</style>

<!--
Colors map prompt phrases to the principles they produced (my reading):
"static readonly copy" → I, II · "Jira DC board" → IV (credentials) · "self consistent" → V (deterministic snapshot) · stack → React/Vite.
Hollow dots: added by the agent without being asked.
Full file: jira-mirror/.specify/memory/constitution.md
-->

---

# jira-mirror · specify

<div class="mt-4 flex items-center gap-4 text-sm">

<div class="w-[34%] shrink-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">One sentence in</div>
  <div class="rounded-lg bg-[#0d1117] text-[#e6edf3] p-4 font-mono leading-relaxed shadow-lg">
    <span class="text-[#3fb950]">/speckit-specify</span>
    Please create scaffold for
    <span class="hl hl-a">readonly kanban board</span>
    that has jira-like behavior that shows
    <span class="hl hl-b">task details</span>
    and <span class="hl hl-c">comments</span>
    in <span class="hl hl-b">right sidebar by click on task card</span>
  </div>
</div>

<div class="flex flex-col items-center shrink-0 opacity-70">
  <carbon:arrow-right class="text-4xl" />
</div>

<div class="flex-1 min-w-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">279 lines out: <code>specs/001-kanban-scaffold/spec.md</code></div>
  <div class="rounded-lg border border-primary/30 bg-primary/5 p-4 leading-snug">
    <div class="font-semibold mb-1">User stories, each independently testable</div>
    <div><span class="dot dot-a" /> <b>P1</b> View the Kanban Board <span class="opacity-60">(MVP)</span></div>
    <div><span class="dot dot-b" /> <b>P2</b> Open Task Details in the Right Sidebar</div>
    <div><span class="dot dot-c" /> <b>P3</b> Read Comments on the Selected Task</div>
    <div class="font-semibold mt-3 mb-1">20 functional requirements, e.g.</div>
    <div><span class="dot dot-a" /> <b>FR-005</b> no editing, dragging or status-change affordances</div>
    <div><span class="dot dot-none" /> <b>FR-012</b> data from a bundled snapshot, no runtime calls</div>
    <div class="font-semibold mt-3 mb-1">Plus</div>
    <div><span class="dot dot-none" /> Entities: Board, Column, Task, Comment, Author</div>
    <div><span class="dot dot-none" /> SC-003 card switch &lt; 200 ms · edge cases · assumptions</div>
  </div>
</div>

</div>

<div v-click class="mt-5 text-center opacity-80">

Only *what* and *why*: no React, no Vite in the spec. The constitution still leaks in (FR-012). **Step 1: read it.**

</div>

<style>
.hl { border-radius: 4px; padding: 0 3px; }
.hl-a { background: rgba(59, 130, 246, 0.35); }
.hl-b { background: rgba(239, 68, 68, 0.35); }
.hl-c { background: rgba(234, 179, 8, 0.35); }
.dot { display: inline-block; width: 0.6rem; height: 0.6rem; border-radius: 9999px; margin-right: 0.25rem; }
.dot-a { background: rgb(59, 130, 246); }
.dot-b { background: rgb(239, 68, 68); }
.dot-c { background: rgb(234, 179, 8); }
.dot-none { border: 1px solid currentColor; opacity: 0.5; }
</style>

<!--
Colors map prompt phrases to what they produced: "readonly kanban board" → P1, FR-005 · "task details … right sidebar … click on task card" → P2 · "comments" → P3.
Hollow dots: not in the prompt; FR-012 comes from the constitution (Static-First, Snapshot Pipeline).
The spec also has a Clarifications section: that's filled in by step 2 (next slide).
Full file: jira-mirror/specs/001-kanban-scaffold/spec.md
-->

---

# jira-mirror · clarify

<div class="mt-4 flex items-start gap-4 text-sm">

<div class="w-[24%] shrink-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">No input needed</div>
  <div class="rounded-lg bg-[#0d1117] text-[#e6edf3] p-4 font-mono leading-relaxed shadow-lg">
    <span class="text-[#3fb950]">/speckit-clarify</span>
  </div>
  <div class="mt-3 opacity-70 leading-snug">The agent scans <code>spec.md</code> for gaps and asks one question at a time, each with suggested answers</div>
</div>

<div class="flex-1 min-w-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">5 questions → 5 decisions → written back into <code>spec.md</code></div>
  <div class="rounded-lg border border-primary/30 bg-primary/5 p-3 leading-snug">
    <div class="qa"><span class="q">Sidebar next to the board?</span><span class="a">Push-aside: board reflows, both scroll</span><span class="fr">FR-013</span></div>
    <div class="qa"><span class="q">Selected task in the URL?</span><span class="a">Hash deep-link, back/forward work</span><span class="fr">FR-014, 015</span></div>
    <div class="qa"><span class="q">Accessibility floor?</span><span class="a">Keyboard-operable baseline, focus management</span><span class="fr">FR-016–020</span></div>
    <div class="qa"><span class="q">Card order in a column?</span><span class="a">As in the snapshot, no client sorting</span><span class="fr">FR-003</span></div>
    <div class="qa"><span class="q">Fields on every card?</span><span class="a">Id, title, assignee, priority, labels</span><span class="fr">FR-004</span></div>
  </div>
</div>

</div>

<div v-click class="mt-5 text-center opacity-80">

Each answer is a decision the agent would otherwise have guessed. 8 of 20 requirements came from here. **Step 2: answer them.**

</div>

<style>
.qa {
  display: grid;
  grid-template-columns: 1.1fr 1.6fr auto;
  gap: 0.75rem;
  align-items: baseline;
  padding: 0.45rem 0.25rem;
  border-bottom: 1px solid rgba(128, 128, 128, 0.2);
}
.qa:last-child { border-bottom: none; }
.q { font-weight: 600; }
.a { opacity: 0.85; }
.a::before { content: '→ '; opacity: 0.5; }
.fr {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.75rem;
  padding: 0.1rem 0.4rem;
  border-radius: 4px;
  background: rgba(59, 130, 246, 0.25);
  white-space: nowrap;
}
</style>

<!--
Source: Clarifications section of jira-mirror/specs/001-kanban-scaffold/spec.md (session 2026-05-29).
New requirements from the answers: FR-013 (push-aside), FR-014/015 (hash deep-link), FR-016–020 (keyboard and accessibility).
FR-003 (card order) and FR-004 (card fields) were tightened by the answers.
-->

---

# jira-mirror · plan

<div class="mt-4 flex items-start gap-4 text-sm">

<div class="w-[24%] shrink-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">Spec in</div>
  <div class="rounded-lg bg-[#0d1117] text-[#e6edf3] p-4 font-mono leading-relaxed shadow-lg">
    <span class="text-[#3fb950]">/speckit-plan</span>
  </div>
  <div class="mt-3 opacity-70 leading-snug">Reads <code>spec.md</code> and the constitution; now the <i>how</i></div>
</div>

<div class="flex-1 min-w-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">5 files out: plan, research, data model, contract, quickstart</div>
  <div class="rounded-lg border border-primary/30 bg-primary/5 p-4 leading-snug">
    <div class="font-semibold mb-1"><code>plan.md</code>: stack</div>
    <div>React 19 · Vite 6 · TypeScript 5.6 strict · Vitest + Playwright + axe</div>
    <div class="font-semibold mt-3 mb-1"><code>research.md</code>: 7 decisions, e.g.</div>
    <div>Routing: hand-rolled <code>useHashRoute</code>, no router library</div>
    <div>State: local React state only · Styling: CSS Modules + tokens</div>
    <div class="font-semibold mt-3 mb-1">Also</div>
    <div><code>data-model.md</code> · <code>contracts/snapshot.schema.json</code> · <code>quickstart.md</code> · full file tree for <code>src/</code> and <code>tests/</code></div>
    <div class="font-semibold mt-3 mb-1">Constitution Check</div>
    <div><span class="pass">I ✓</span> <span class="pass">II ✓</span> <span class="pass">III ✓</span> <span class="pass">IV ✓</span> <span class="pass">V ✓</span> <span class="opacity-60 ml-1">before research and again after design</span></div>
  </div>
</div>

</div>

<div v-click class="mt-5 text-center opacity-80">

The plan is gated by the constitution: any violation must be justified in writing. **Step 3: review the decisions.**

</div>

<style>
.pass {
  display: inline-block;
  padding: 0 0.4rem;
  border-radius: 4px;
  background: rgba(34, 197, 94, 0.25);
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.75rem;
}
</style>

<!--
Source: jira-mirror/specs/001-kanban-scaffold/ — plan.md (192 lines), research.md (221), data-model.md (170), quickstart.md (172), contracts/snapshot.schema.json.
Complexity Tracking table is empty: no violations to justify.
quickstart.md uses pnpm (pnpm create vite, pnpm install).
-->

---

# jira-mirror · tasks

<div class="mt-4 flex items-start gap-4 text-sm">

<div class="w-[24%] shrink-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">Plan in</div>
  <div class="rounded-lg bg-[#0d1117] text-[#e6edf3] p-4 font-mono leading-relaxed shadow-lg">
    <span class="text-[#3fb950]">/speckit-tasks</span>
  </div>
  <div class="mt-3 opacity-70 leading-snug">Turns the plan into small, ordered, checkable steps</div>
</div>

<div class="flex-1 min-w-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">51 tasks out: <code>tasks.md</code>, 33 can run in parallel <code>[P]</code></div>
  <div class="rounded-lg border border-primary/30 bg-primary/5 p-4 leading-snug">
    <div v-for="[name, n, color] in [
      ['Setup', 9, 'rgba(148,163,184,0.6)'], ['Foundational', 15, 'rgba(148,163,184,0.6)'],
      ['US1 · Board 🎯 MVP', 9, 'rgb(59,130,246)'], ['US2 · Sidebar', 10, 'rgb(239,68,68)'],
      ['US3 · Comments', 4, 'rgb(234,179,8)'], ['Polish', 4, 'rgba(148,163,184,0.6)'],
    ]" :key="name" class="phase">
      <span class="phase-name">{{ name }}</span>
      <span class="phase-bar" :style="{ width: n * 1.6 + 'rem', background: color }" />
      <span class="phase-n">{{ n }}</span>
    </div>
    <div class="font-semibold mt-3 mb-1">Every task names a file and the requirements it covers</div>
    <div class="font-mono text-xs opacity-90">- [ ] T026 [P] [US1] Implement <b>src/components/Card.tsx</b>: native &lt;button&gt; (FR-016/017), aria-label (FR-020), FR-004 fields…</div>
  </div>
</div>

</div>

<div v-click class="mt-5 text-center opacity-80">

Phases follow the user stories, each with a checkpoint: you can stop after US1 and ship an MVP. **Step 4: check the order.**

</div>

<style>
.phase { display: flex; align-items: center; gap: 0.6rem; margin: 0.2rem 0; }
.phase-name { width: 11rem; flex-shrink: 0; }
.phase-bar { display: inline-block; height: 0.8rem; border-radius: 3px; }
.phase-n { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.75rem; opacity: 0.8; }
</style>

<!--
Source: jira-mirror/specs/001-kanban-scaffold/tasks.md (242 lines).
Colors match the user stories on the specify slide: US1 blue, US2 red, US3 yellow.
Checkpoints, e.g. after Phase 3: "US1 is independently shippable. pnpm dev shows the board; board-renders.spec.ts passes."
Tests are included because the plan committed to Vitest + Playwright.
-->

---

# jira-mirror · implement

<div class="mt-4 flex items-start gap-4 text-sm">

<div class="w-[24%] shrink-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">Tasks in</div>
  <div class="rounded-lg bg-[#0d1117] text-[#e6edf3] p-4 font-mono leading-relaxed shadow-lg">
    <span class="text-[#3fb950]">/speckit-implement</span>
  </div>
  <div class="mt-3 opacity-70 leading-snug">Works through <code>tasks.md</code> phase by phase, ticking each task off</div>
</div>

<div class="flex-1 min-w-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">One commit out: <code>10318f7 feat: board scaffold impl</code></div>
  <div class="rounded-lg border border-primary/30 bg-primary/5 p-4 leading-snug">
    <div class="grid grid-cols-3 gap-3 text-center mb-3">
      <div><div class="text-3xl font-bold">51/51</div><div class="opacity-70">tasks done</div></div>
      <div><div class="text-3xl font-bold">22</div><div class="opacity-70">files in <code>src/</code></div></div>
      <div><div class="text-3xl font-bold">18</div><div class="opacity-70">test files</div></div>
    </div>
    <div>~1.2k lines of components, hooks and CSS + a 627-line fixture snapshot</div>
    <div>~1.1k lines of tests: 12 unit (Vitest), 6 end-to-end (Playwright + axe)</div>
    <div class="mt-2 opacity-80">Files match the plan's tree almost 1:1: <code>Board</code>, <code>Column</code>, <code>Card</code>, <code>Sidebar</code>, <code>useHashRoute</code>, <code>useFocusReturn</code>…</div>
  </div>
</div>

</div>

<div v-click class="mt-5 text-center opacity-80">

No surprises in the code: every file was already named in the plan. **Step 6: let it run, review the diff.**

</div>

<!--
Source: jira-mirror git history, commit 10318f7 (merged to main as e665834).
Counts: 22 files under src/, 12 under tests/unit (incl. setup.ts), 6 under tests/e2e. Lines from git numstat: src 1849 (incl. 627-line fixture.json), tests 1100.
Small extras beyond the plan: src/lib/initials.ts, tests/unit/snapshot.test.ts, useFocusReturn.test.ts.
TODO: what went well, what needed intervention.
-->

---

# jira-mirror · converge

<div class="mt-4 flex items-start gap-4 text-sm">

<div class="w-[24%] shrink-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">Code in</div>
  <div class="rounded-lg bg-[#0d1117] text-[#e6edf3] p-4 font-mono leading-relaxed shadow-lg">
    <span class="text-[#3fb950]">/speckit-converge</span>
  </div>
  <div class="mt-3 opacity-70 leading-snug">Checks the code itself, not the ticked boxes</div>
</div>

<div class="flex-1 min-w-0">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">Checked against</div>
  <div class="rounded-lg border border-primary/30 bg-primary/5 p-4 leading-snug">
    <div class="grid grid-cols-4 gap-3 text-center">
      <div><div class="text-2xl font-bold">20</div><div class="opacity-70">requirements<br><span class="text-xs">FR-001–020</span></div></div>
      <div><div class="text-2xl font-bold">3</div><div class="opacity-70">user stories<br><span class="text-xs">+ acceptance</span></div></div>
      <div><div class="text-2xl font-bold">51</div><div class="opacity-70">tasks<br><span class="text-xs">even ticked ones</span></div></div>
      <div><div class="text-2xl font-bold">5</div><div class="opacity-70">principles<br><span class="text-xs">constitution</span></div></div>
    </div>
    <div class="mt-4 flex justify-center gap-2 font-mono text-xs">
      <span class="gap0">missing 0</span><span class="gap0">partial 0</span><span class="gap0">contradicts 0</span><span class="gap0">unrequested 0</span>
    </div>
    <div class="mt-4 rounded-md bg-[#0d1117] text-[#e6edf3] px-4 py-3 font-mono text-center">
      ✅ Converged — the implementation satisfies the spec, plan, and tasks.
    </div>
  </div>
</div>

</div>

<div v-click class="mt-5 text-center opacity-80">

No gaps, so <code>tasks.md</code> stays byte-for-byte unchanged. Here one pass was enough. **Step 7: repeat until converged.**

</div>

<style>
.gap0 {
  padding: 0.15rem 0.5rem;
  border-radius: 4px;
  background: rgba(34, 197, 94, 0.2);
}
</style>

<!--
Result for feature 001: converged on the first run, no Convergence phase appended to tasks.md.
With gaps, converge would append "## Phase 7: Convergence" with tasks like "T052 … per FR-0xx (partial)", then you run implement again.
-->

---

# jira-mirror · totals

<span class="opacity-60">9 features, from the kanban scaffold to Jira export, mTLS and attachments</span>

<div grid="~ cols-4 gap-3" class="mt-5 text-center">
  <div v-for="[n, label, sub] in [
    ['23', 'user stories', 'across 9 specs'],
    ['136', 'requirements', 'FR-xxx, + 57 success criteria'],
    ['15', 'clarify answers', 'decisions not guessed'],
    ['262', 'tasks', 'all done, 160 parallel'],
  ]" :key="label" class="stat">
    <div class="text-4xl font-bold">{{ n }}</div>
    <div class="mt-1 font-semibold">{{ label }}</div>
    <div class="text-xs opacity-60">{{ sub }}</div>
  </div>
</div>

<div class="mt-6 text-sm">
  <div class="text-xs uppercase tracking-wider opacity-60 mb-2">Lines in the repo</div>
  <div v-for="[label, k, color, note] in [
    ['Specs', 12.5, 'rgb(59,130,246)', 'spec, plan, research, data model, tasks… (70 files)'],
    ['Tests', 7.5, 'rgb(34,197,94)', 'unit + end-to-end, app and export tool (41 files)'],
    ['Code', 5.1, 'rgb(234,179,8)', 'React app 2.4k + Jira export tool 2.7k'],
  ]" :key="label" class="line-row">
    <span class="w-14 font-semibold">{{ label }}</span>
    <span class="line-bar" :style="{ width: k * 2.6 + 'rem', background: color }" />
    <span class="font-mono">{{ k }}k</span>
    <span class="opacity-60 text-xs">{{ note }}</span>
  </div>
</div>

<div v-click class="mt-5 text-center opacity-80">

More lines of spec than code, and more tests than code. The code is the smallest part.

</div>

<style>
.stat {
  padding: 0.9rem 0.5rem;
  border-radius: 10px;
  border: 1px solid rgba(128, 128, 128, 0.25);
  background: rgba(128, 128, 128, 0.06);
}
.line-row { display: flex; align-items: center; gap: 0.75rem; margin: 0.35rem 0; }
.line-bar { display: inline-block; height: 1rem; border-radius: 4px; }
</style>

<!--
Counted from jira-mirror (git-tracked files only):
- specs/: 9 features, 70 files, 12,458 lines of Markdown; constitution 154 lines
- user stories 23 · FR 136 · SC 57 · clarify Q&As 15 · tasks 262 (all [X]), 160 marked [P]
- code: src/ 2,411 (24 files, excl. JSON fixture) · tools/jira-export 2,667 · scripts 50
- tests: tests/ 2,751 (26 files) · tools/jira-export/tests 4,772 (15 files)
-->

---
layout: section
---

<div class="bricks" aria-hidden="true">
  <div
    v-for="[label, color, x, y, rot] in [
      ['preset', '#f97316', 6, 12, -8], ['extension', '#3b82f6', 70, 8, 6], ['workflow', '#22c55e', 78, 70, -5],
      ['override', '#eab308', 8, 72, 7], ['bundle', '#a855f7', 40, 84, -3], ['integration', '#ef4444', 80, 36, 10],
      ['hook', '#06b6d4', 14, 42, -12], ['gate', '#ec4899', 36, 6, 4],
    ]"
    :key="label"
    class="brick"
    :style="{ left: x + '%', top: y + '%', backgroundColor: color, transform: `rotate(${rot}deg)` }"
  >{{ label }}</div>
</div>

<div class="relative z-10">

# Making it yours

<div class="mt-2 text-2xl opacity-80">Adaptations, extensions, presets, workflows 🛠️</div>

</div>

<style>
.slidev-layout.section {
  background-color: #1e1b2e !important;
  background-image: radial-gradient(circle at 50% 50%, rgba(249, 115, 22, 0.16), transparent 60%) !important;
  color: white;
  overflow: hidden;
}
.slidev-layout.section h1 {
  color: white;
}
.bricks {
  position: absolute;
  inset: 0;
  pointer-events: none;
}
.brick {
  position: absolute;
  padding: 1.1rem 1.2rem 0.5rem;
  border-radius: 6px;
  color: white;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-weight: 700;
  font-size: 1rem;
  opacity: 0.85;
  box-shadow: inset 0 -6px 0 rgba(0, 0, 0, 0.2), 0 6px 16px rgba(0, 0, 0, 0.35);
  /* studs on top, like a toy building brick */
  background-image: radial-gradient(circle, rgba(255, 255, 255, 0.35) 5px, transparent 6px);
  background-size: 26px 18px;
  background-repeat: repeat-x;
  background-position: 6px 0;
}
</style>

---

# Adaptations

<span class="opacity-60">The built-in SDD process is a starting point, not a limit</span>

<div class="mt-4 text-sm">

| I want to… | Use |
| --- | --- |
| Tweak one template in one project | **Project-local override** in `.specify/templates/overrides/` |
| Change format, terminology or standards of specs, plans, tasks | **Preset** |
| Add a new command, quality gate, external tool or whole process | **Extension** |
| Automate a multi-step run with gates and checks | **Workflow** |
| Switch or add a coding agent | **Integration** |
| Give a role or team a complete setup in one step | **Bundle** |

</div>

<div class="mt-4 text-sm opacity-80">

👉 Start with the smallest change that does the job. Find components with `specify extension|preset|workflow|bundle search`.

</div>

<!--
Bundled first-party processes besides SDD: bug fixing (`specify extension add bug`) and idea assessment (`specify extension add assess`).
Catalog listings are not audits: review community components before installing.
-->

---

# Extensions

<span class="opacity-60">Add capabilities: commands, templates, scripts and hooks. Example: `git`</span>

<div grid="~ cols-[1fr_1fr] gap-8" class="mt-4 text-sm">

<div>

```bash
specify extension add git
```

**Commands**
- `speckit.git.initialize`: init the repo
- `speckit.git.feature`: create a `001-feature-name` branch
- `speckit.git.validate`: check branch naming
- `speckit.git.commit`: auto-commit

**Hooks** run them around core steps
- `before_specify` → create a feature branch
- `before_*` / `after_*` → commit (opt-in)

</div>

<div>

`.specify/extensions/git/git-config.yml`

```yaml
branch_numbering: sequential  # or timestamp
branch_template: "{author}/{app}/{number}-{slug}"
commit_style: conventional    # agent writes the message
auto_commit:
  default: false
  after_specify:
    enabled: true
```

Other examples: `bug`, `assess`, Jira, post-implementation code review

</div>

</div>

---

# Presets

<span class="opacity-60">Change what existing steps produce, without forking Spec Kit</span>

<div grid="~ cols-[1fr_1fr] gap-6" class="mt-3 text-sm">

<div>

**Real example:** [Explicit Task Dependencies](https://github.com/Quratulain-bilal/spec-kit-preset-explicit-task-dependencies)<br>
<span class="opacity-70">Makes `/speckit.tasks` declare dependencies between tasks</span>

```bash
specify preset add --from https://github.com/Quratulain-bilal/\
spec-kit-preset-explicit-task-dependencies/archive/refs/tags/v1.0.0.zip
```

`preset.yml`: what it replaces

```yaml
provides:
  templates:
    - { type: template, name: tasks-template, replaces: tasks-template }
    - { type: command, name: speckit.tasks, replaces: speckit.tasks }
```

</div>

<div>

`tasks.md` **before**

```md
- [ ] T014 [US1] Implement UserService
```

`tasks.md` **after**

```md
- [ ] T014 [US1] Implement UserService (depends on T012, T013)

## Execution Wave DAG
Wave 1 (no dependencies):
  T001  Create project structure
Wave 2 (T001 done):
  T002  Initialize project (depends on T001)
  T003  Configure linting (depends on T001)
```

</div>

</div>

<div class="mt-3 text-xs opacity-80">

**Your own:** one project → `.specify/templates/overrides/` · whole team → your own `preset.yml`, `specify preset add --dev`
<br>
**More real presets:** `lean` (bundled, minimal prompts) · `claude-ask-questions` (Claude Code question picker) · `db-standards` · `a11y-governance`

</div>

<style>
/* dense slide: smaller code so both columns and the bottom strip fit */
.slidev-layout {
  --slidev-code-font-size: 10px;
  --slidev-code-line-height: 15px;
}
.slidev-layout :deep(pre) {
  margin-top: 0.4rem;
  margin-bottom: 0.6rem;
}
</style>

<!--
Resolution order, first match wins: project-local overrides → presets (by priority) → extensions → core defaults.
Composition strategies: replace, prepend, append, wrap.
`specify preset resolve tasks-template` shows which file wins.
Community presets are not audited: read the source before installing.
-->


---

# Workflows

<span class="opacity-60">YAML pipelines with gates, external tools and other agents</span>

<div grid="~ cols-[2fr_3fr] gap-6" class="mt-4 text-sm">

<div>

- Chain commands, prompts and shell steps
- **Gates** pause for human approval
- **Shell** steps: linters, tests, scripts
- **Prompt** steps can use another agent as reviewer
- Loops, branches, fan-out / fan-in
- Runs are resumable
- Bundled `speckit` workflow: review gates after spec and plan

```bash
specify workflow run speckit \
  --input spec="Build a kanban board"
specify workflow resume <run_id>
```

</div>

<div>

```yaml
steps:
  - id: specify
    command: speckit.specify
    input: { args: "{{ inputs.spec }}" }
  - id: review-spec
    type: gate
    message: "Review the spec before planning"
    options: [approve, reject]
    on_reject: retry
  - id: plan
    command: speckit.plan
  - id: second-opinion
    type: prompt
    integration: codex      # a different agent
    prompt: "Review plan.md against spec.md"
  - id: checks
    type: shell
    run: "npm run lint && npm test"
```

</div>

</div>

<!--
Not to be confused with GitHub Actions workflows.
Overlays let you change an installed workflow without forking it; slots are extension points.
-->

---

# Others

<span class="opacity-60">Off-toolkit skills and tools still matter: you don't have to fit everything into the toolkit's extension model</span>

<div grid="~ cols-3 gap-4" class="mt-6">

<div class="rounded-lg border border-primary/30 bg-primary/10 p-4">
  <carbon:skill-level-advanced class="text-2xl text-primary" />
  <div class="mt-2 font-semibold">Agent skills</div>
  <div class="text-sm opacity-75">TDD, systematic debugging, code review: e.g. Superpowers next to Spec Kit</div>
</div>

<div class="rounded-lg border border-primary/30 bg-primary/10 p-4">
  <carbon:plug class="text-2xl text-primary" />
  <div class="mt-2 font-semibold">MCP servers</div>
  <div class="text-sm opacity-75">Jira, docs, browser, database: real context during plan and implement</div>
</div>

<div class="rounded-lg border border-primary/30 bg-primary/10 p-4">
  <carbon:document-tasks class="text-2xl text-primary" />
  <div class="mt-2 font-semibold">Project instructions</div>
  <div class="text-sm opacity-75"><code>CLAUDE.md</code> / <code>AGENTS.md</code>: conventions and commands for every session</div>
</div>

<div class="rounded-lg border border-primary/30 bg-primary/10 p-4">
  <carbon:flash class="text-2xl text-primary" />
  <div class="mt-2 font-semibold">Agent hooks</div>
  <div class="text-sm opacity-75">Format and lint on every edit, block dangerous commands</div>
</div>

<div class="rounded-lg border border-primary/30 bg-primary/10 p-4">
  <carbon:tool-kit class="text-2xl text-primary" />
  <div class="mt-2 font-semibold">Plain dev tooling</div>
  <div class="text-sm opacity-75">Tests, type checkers, linters, CI: the checks don't care who wrote the code</div>
</div>

<div class="rounded-lg border border-primary/30 bg-primary/10 p-4">
  <carbon:user-multiple class="text-2xl text-primary" />
  <div class="mt-2 font-semibold">Second opinion</div>
  <div class="text-sm opacity-75">Another agent or a human reviews the spec, the plan and the PR</div>
</div>

</div>

<div v-click class="mt-6 text-center text-lg opacity-80">

`/speckit.implement` runs inside your agent: whatever the agent can use, the spec workflow can use

</div>

<!--
The toolkit gives structure (spec → plan → tasks); the agent's own ecosystem does the heavy lifting.
Write an extension only when you need it inside the toolkit's flow (hooks, gates, shared distribution).
-->

---

# Links

<div class="mt-6 flex flex-col gap-5">

<div class="flex gap-4">
  <carbon:book class="text-3xl shrink-0 opacity-70" />
  <div>
    <a href="https://www.manning.com/books/spec-driven-development" target="_blank" class="text-xl"><b>Spec-Driven Development</b></a> <span class="opacity-60">· Hari Krishnan, Manning</span>
    <div class="text-sm opacity-50">manning.com/books/spec-driven-development</div>
  </div>
</div>

<div class="flex gap-4">
  <carbon:logo-youtube class="text-3xl shrink-0 opacity-70" />
  <div>
    <a href="https://www.youtube.com/watch?v=o_2DWd7i8BI" target="_blank" class="text-xl"><b>Hari Krishnan helps large teams adopt spec driven development at scale</b></a> <span class="opacity-60">· Engineering With AI</span>
    <div class="text-sm opacity-50">youtube.com/watch?v=o_2DWd7i8BI</div>
  </div>
</div>

<div class="flex gap-4">
  <carbon:document class="text-3xl shrink-0 opacity-70" />
  <div>
    <a href="https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html" target="_blank" class="text-xl"><b>Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl</b></a> <span class="opacity-60">· Birgitta Böckeler</span>
    <div class="text-sm opacity-50">martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html</div>
  </div>
</div>

<div class="flex gap-4">
  <carbon:logo-linkedin class="text-3xl shrink-0 opacity-70" />
  <div>
    <a href="https://www.linkedin.com/posts/kentbeck_the-descriptions-of-spec-driven-development-share-7413956150141976576-DL3f/" target="_blank" class="text-xl"><b>Kent Beck on Spec-Driven Development</b></a> <span class="opacity-60">· LinkedIn post</span>
    <div class="text-sm opacity-50">"…emphasize writing the whole specification before implementation."</div>
  </div>
</div>

</div>

---
layout: center
---

<div class="flex items-center gap-14">

<img src="./picture.jpg" alt="Alik Kurdyukov" class="rounded-full w-56 h-56 object-cover shadow-xl shrink-0" />

<div>

# Thank you!

Questions?

<div class="mt-8 flex flex-col items-start gap-3 text-lg">
  <a href="mailto:alik@kurdyukov.com" class="flex items-center gap-3"><carbon:email /> alik@kurdyukov.com</a>
  <a href="https://t.me/AlikKurdyukov" target="_blank" class="flex items-center gap-3"><carbon:send /> @AlikKurdyukov</a>
  <a href="https://github.com/akurdyukov" target="_blank" class="flex items-center gap-3"><carbon:logo-github /> github.com/akurdyukov</a>
  <a href="https://www.linkedin.com/in/akurdyukov" target="_blank" class="flex items-center gap-3"><carbon:logo-linkedin /> linkedin.com/in/akurdyukov</a>
</div>

</div>

</div>
