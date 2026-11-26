---
theme: seriph
background: /cover.jpg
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

# Spec-Driven Development

From vibe coding to specs that agents can follow

<div class="mt-12 text-xl font-semibold">Alik Kurdyukov</div>
<div class="text-sm opacity-75">CTO, Passware, UnitedTraders</div>

<div class="abs-br m-4 text-xs opacity-60">
  Photo: <a href="https://unsplash.com/photos/wall-covered-with-many-pinned-letters-and-notes-q8QjwXBYBso" target="_blank">Nhi Ly / Unsplash</a>
</div>

<style>
/* the photo is light and busy: darken more than seriph's default overlay */
.slidev-layout.cover {
  background-image: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.6)), url(/cover.jpg) !important;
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
2. Vibe coding problem: context rot
3. Spec-Driven as remediation
4. Toolkits available
5. Spec Kit introduction and overview
6. Spec Kit steps 0–6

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

# Vibe coding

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

<!--
Context rot: model quality degrades as context grows, even well within the context window limit.
TODO: add a concrete war story.
-->

---
layout: section
---

# Spec-Driven as remediation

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

# Spec Kit

Introduction and overview

---

# Spec Kit overview

<div class="flex items-center justify-between gap-1 my-8">
  <template v-for="(step, i) in ['constitution', 'specify', 'clarify', 'plan', 'tasks', 'implement', 'converge']" :key="step">
    <carbon:arrow-right v-if="i > 0" class="shrink-0 opacity-50" />
    <div class="flex-1 min-w-0 text-center rounded border border-primary/40 bg-primary/10 px-1 py-2">
      <div class="text-2xl font-bold leading-none">{{ i }}</div>
      <div class="text-xs mt-1 truncate">{{ step }}</div>
    </div>
  </template>
</div>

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

**Answer questions**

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

# Step 5: implement

- The agent works through `tasks.md`
- Each task has its spec and plan as context
- Tests and checkpoints along the way

---

# Step 6: converge

- Bring code and spec back in sync
- TODO: what converge covers

---
layout: section
---

# Practical example

jira-mirror

---

# jira-mirror: the idea

- What it is: TODO
- Why it's a good demo: TODO

---

# jira-mirror · constitution

TODO: excerpt of the generated constitution and what I changed

---

# jira-mirror · specify

TODO: prompt used + excerpt of `spec.md`

---

# jira-mirror · clarify

TODO: questions asked and my answers

---

# jira-mirror · plan

TODO: excerpt of `plan.md`, stack decisions

---

# jira-mirror · tasks

TODO: excerpt of `tasks.md`

---

# jira-mirror · implement

TODO: what went well, what needed intervention

---

# jira-mirror · converge

TODO: drift found and how it was resolved

---
layout: section
---

# Making it yours

Adaptations, extensions, presets, workflows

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
<span class="opacity-70">Teaches `/speckit.tasks` to declare dependencies, so agents know what can run in parallel</span>

```bash
specify preset add --from https://github.com/Quratulain-bilal/\
spec-kit-preset-explicit-task-dependencies/archive/refs/tags/v1.0.0.zip
```

`preset.yml`: what it replaces

```yaml
provides:
  templates:
    - type: template
      name: tasks-template
      replaces: tasks-template
    - type: command
      name: speckit.tasks
      replaces: speckit.tasks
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

**Your own:** one project → copy a template into `.specify/templates/overrides/` · whole team → `preset.yml` + `specify preset add --dev ./my-preset`
<br>
**More real presets:** `lean` (bundled, minimal prompts) · `claude-ask-questions` (clarify via Claude Code's question picker) · `db-standards` · `a11y-governance`

</div>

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
</div>

</div>

</div>
