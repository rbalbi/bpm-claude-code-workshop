# From Soloist to Conductor: The New PM Operating Mode

**Workshop outline — 33 slides built (framing + Getting Set Up + Workblock 1 + start of Workblock 2)**
Format per slide: **Title** → on-screen bullets → speaker notes (talk track).

---

## Part 0 — Open

---

### Slide 1 — Title

- **From Soloist to Conductor**
- Subtitle: *The New PM Operating Mode*
- Presenter / date

**Speaker notes:** Open with a question to the room: "How many of you spent more than half your week last week personally writing something — a PRD, a deck, an analysis — that a tool could have drafted for you?" Let hands go up. Set the tone: this is a workshop about how the job is changing, not a Claude tutorial. We'll set the frame, cover the foundational primitives, and then do three hands-on workblocks so you leave with something you've actually built.

---

### Slide 2 — The Core Message

- **The PM job is moving from *doing* to *orchestrating and reviewing.***
- Today is about what that actually looks like in practice.

**Speaker notes:** Land the thesis hard before anything else. Tell them everything in the next session ladders back to this one sentence. This isn't about a new tool — it's about a new operating mode for the job itself. If they only remember one slide, it's this one.

---

### Slide 3 — About Me

- **[Name] — [Role] at [Company]**
- [N years] in product. Previously shipped [1–2 notable products or companies].
- Built the **UX Prompter** and **Design to Stories** agents you'll see in Workblock 2.
- Working this way for [N months]. *Today's promise: everything I show you, I use weekly. No theater.*

**Speaker notes:** Keep this short — 60 seconds max. The room doesn't need your full bio; they need to know you actually use this stuff and have made the mistakes they're about to make.

The single most credibility-building line in a workshop like this isn't *"I worked at [big company]"* — it's *"I've made every mistake I'm about to warn you about."* Lean into that. If you have a specific failure story — a folder structure that didn't work, an MCP setup that took three tries, an agent that did the wrong thing for two weeks before you caught it — drop one in. The audience trusts the presenter who admits they've gotten it wrong.

Bridge to the next slide: *"OK, here's what we're going to cover."*

---

### Slide 4 — What We'll Cover

- **The Frame** — From soloist to conductor
- **The Furniture** — Folders, MCPs, IDEs
- **Getting Set Up** — Your first 10 minutes hands-on
- **Workblock 1** — From PRD to user stories
- **Workblock 2** — Creating your first agent
- **Workblock 3** — Making and shipping

**Speaker notes:** Here's the arc. The first two pieces — the frame and the furniture — are the conceptual setup: why the job is changing and the primitives you need to be productive in the new mode.

Then we get hands-on. **Getting Set Up** is the ten-minute on-ramp — subscription, IDE, the four MCPs that matter, and what the first session actually feels like. From there, three workblocks anchored in real PM work. **Workblock 1** takes you end-to-end from five raw user interviews to insights, a live PRD, CPO-style feedback, a UI prompt for Google Stitch, and user stories. **Workblock 2** is your first agent — we cover the Skills-vs-Agents distinction and live-build an agent together. **Workblock 3** is the prototyping skill that changes your relationship with engineering — turning written specs into working HTML/React artifacts in under two minutes, closing the Figma-to-code handoff, owning tiny PRs without bugging an engineer, and spelunking data from a CSV.

By the end you should be able to take one real piece of your job home and run it through this mode.

---

## Part 1 — The Frame

---

### Slide 5 — The Old PM Job: Doing

- Write the PRD
- Build the deck
- Run the analysis
- Synthesize the research

**Speaker notes:** Walk through the muscle memory. This is what most of us were promoted on. Every artifact on this list is something you personally produced. Notice the job description is a list of verbs *you* do. Nothing wrong with it — it built our careers — but pay attention to what it implies about the limit.

---

### Slide 6 — The Ceiling

- That version of the role has a hard ceiling.
- The ceiling = as much as one person can personally produce.

**Speaker notes:** The cap isn't your ambition or your taste — it's hours in a day. The PMs hitting that ceiling and the PMs who aren't are starting to look very different. Foreshadow the next slide: the bottleneck is moving.

---

### Slide 7 — The Shift

- **From typewriter to team.**
- The PMs getting the most out of Claude don't use it as a faster keyboard.
- They use it as a team they orchestrate and review.

**Speaker notes:** This is the move. If you treat Claude as a faster way to produce the same artifacts, maybe you raise your ceiling 30%. If you treat it as a team you direct, "ceiling" stops being the right metaphor. The job becomes orchestration. Everything that follows in this workshop is downstream of that single reframing.

---

### Slide 8 — What Actually Matters (and what doesn't)

- The skill that matters isn't prompting. It's PM skill, **concentrated.**
- Sharp questions
- Discovery
- Clear context
- Stakeholder alignment
- Spotting when something's off
- Knowing when to ship

**Speaker notes:** Note what's *not* on this list: clever wording, prompt templates, secret incantations. Everything on this list is something you were already supposed to be good at — Claude just makes each one matter more. If you were a sharp-questions PM before, you'll thrive in this mode. If you were a typing-fast PM, you're in trouble. The shift compresses the role down to its most PM-shaped skills.

---

### Slide 9 — The Industry Is Catching Up

- This isn't just a vibe — orgs are formalizing it.
- Amazon eliminating job titles — *USA Today*, Apr 23, 2026
- "I still can't believe I'm writing this…" — Jeremie Guedj, LinkedIn

**Speaker notes:** Two data points from the last few weeks. Amazon is restructuring around the *work*, not the title — the title-less org is downstream of the orchestrator model. Jeremie's post articulates the same shift from the inside of a PM org. The organizational layer is now formally embracing what the best individual PMs figured out a year ago.

---

### Slide 10 — The Trap Most People Miss

- Orchestrator does **not** mean less technical.
- A TI-89 to a non-mathematician: a calculator with extra buttons.
- A TI-89 to a mathematician: a window into the geometry of equations.
- Same tool. Different leverage. The depth lives in the user.

**Speaker notes:** This is the slide most people get wrong about the new mode. The fantasy is: "I direct, Claude does, I don't need to understand the output." The reality: there is no engineer-in-the-middle anymore translating what Claude hands you. If you can't read it, you can't review it. If you can't review it, you can't direct it. **You can't review what you don't understand** — write this on the whiteboard if you have one.

---

### Slide 11 — The New Technical Bar

- Reviewing *is* a technical skill. The bar is going up, not down.
- Enough system architecture to spot a bad design
- Enough about deploy pipelines to ask "where does this actually run?"
- Enough frontend/backend to know what's likely causing a bug
- Enough database to push back when Claude writes a query that'll break production

**Speaker notes:** "Enough" is the operative word — you don't need to be the engineer, but you need enough vocabulary to call out the thing that's wrong. Each bullet is a place where, in the old model, an engineer would have caught it for you. Now you're the catcher. The good news: "enough" is a much lower bar than "expert," and it compounds fast.

---

### Slide 12 — What to Learn

- The starter pack:
  - What a repo is
  - Git and deployment basics
  - Database management fundamentals

**Speaker notes:** If the previous slide felt overwhelming, start here. This is roughly two weekends of focused work. Once you have these three, the rest of the technical literacy compounds quickly because you can actually read code, run things, and reason about where they live. Tell them: pick one for next week, not all three.

---

### Slide 13 — The Takeaway from Part 1

- **Conductor, not soloist.**
- You're not learning a tool. You're learning a new operating mode.
- Your technical instincts *are* the conducting skill.

**Speaker notes:** One thing to walk out of part one with. Tools come and go — operating modes are sticky. Spend your energy upgrading the mode and the tools will fit themselves around you. The technical depth isn't a side quest; it's the conducting baton.

---

## Part 2 — Foundational Concepts

---

### Slide 14 — Section Divider

- **Foundational Concepts**
- Folders. MCPs. IDEs.

**Speaker notes:** Now we shift from "why" to "what does this look like Monday morning." The next seven slides are the concrete furniture of working this way. Three concepts, in order of how often you'll use them: the mental model, then folders, then MCPs.

---

### Slide 15 — The Mental Model

- **Think in prompts, not just outputs.**
- Prompt → Review → Iterate → Finalize
- The Socratic move: ask Claude what to ask Claude.
- *Old:* "Read my PRD and give me tips."
- *New:* "You're a CPO at a B2B company. What prompt should I give you if I wanted you to critique my PRD and give actionable tips?"

**Speaker notes:** The default move is to skip straight to the deliverable. The high-leverage move is to spend a beat *designing* the prompt — often by asking Claude to design it for you. The Socratic version on screen produces a critique that's an order of magnitude better than the direct ask, and it took five extra seconds. This is the smallest habit change with the biggest payoff in this whole workshop.

---

### Slide 16 — When You're Stuck, Iterate

- The single biggest habit gap between power users and beginners: **willingness to iterate.**
- Stuck? **Take a screenshot. Paste it. Tell Claude what's wrong.**
- Output not quite right? Don't restart — refine in place.
- The bar isn't "first try perfect." It's *"I kept going until it was right."*

**Speaker notes:** This is a behavior change more than a technique. Most people give Claude one shot, get something 70% right, judge the whole tool by it, and bail. Power users stay in the conversation — the fifth or sixth turn is usually where the real value lands.

The most underrated move: **screenshot whatever's confusing you and drop it in.** A weird error message, a broken UI, a chart that looks wrong, a dashboard you don't understand, an engineer's PR you can't parse — screenshot, paste, ask. Screenshots are the universal escape hatch when words fail you. There's almost nothing you can't get unstuck on if you're willing to take a picture of it and keep iterating.

Train yourself out of the "ask once, hope for the best" pattern. The job is the loop, not the prompt.

---

### Slide 17 — Context: Then vs. Now

- The PM is no longer the only one holding context.
- **Old:** PM as connective tissue. 20–30 min of "where did we land on this?" before every task.
- **New:** Context loaded by default. Local folders + MCPs surface the right pieces on demand.

**Speaker notes:** This is the biggest unlock and the least visible one. Most of the PM job used to be context retrieval and re-distribution — you held the docs, tickets, Slack threads, and meeting notes in your head and re-served them every time someone needed them. That's now infrastructure, not a job. The two pieces that make it work are what we'll spend the rest of the conceptual section on: folders and MCPs.

---

### Slide 18 — IDEs: Where Claude Meets the Tools Your Engineers Use

- An IDE = file navigator + editor + (now) a Claude pane.
- For PMs: write code *and* edit documents in one place.
- Recommend **VS Code**. Cursor is fine for deeper engineering work.
- Claude Code runs in the terminal and plugs into VS Code, Cursor, and Antigravity — same agent, different surface.

**Speaker notes:** Don't get hung up on the choice — VS Code is the safe default and you can switch later. The reason a PM cares is concrete: you can sit in the same file as an engineer, open a PR, highlight a function, and ask Claude about it without leaving the file. That kind of in-context collaboration with engineering didn't exist before. If you do nothing else from this slide, install VS Code and the Claude Code extension this week.

---

### Slide 19 — Markdown: The Universal File

- Learn `.md`. It's the file format of this whole world.
- Plain text + minimal formatting (`#`, `*`, `-`, links)
- Renders everywhere: GitHub, Notion, Linear, Claude
- Diff-able, searchable, version-controllable

**Speaker notes:** PRDs, specs, notes, even decks can start as markdown. The reason to learn it is utilitarian: every tool we're about to talk about — folders, CLAUDE.md, Claude Code itself — speaks markdown by default. It's the lingua franca. Twenty minutes with a cheat sheet and you're fluent for life.

---

### Slide 20 — Folders: The Load-Bearing Concept

- One folder per recurring workflow. `CLAUDE.md` is its memory.
- Claude Code is anchored to a working directory — it only sees what's in that folder.
- `CLAUDE.md` loads automatically every session — project context, style guides, "always do this / never do that."
- `/prds` → company PRD template baked in
- `/research` → seeded with personas
- `/metrics` → your dashboard schema
- You're building a **private context library.**

**Speaker notes:** This is the most undersold idea in the workshop. Folders feel like an implementation detail; they're actually the *org chart of your work.* Each folder is a workspace with memory. **[LIVE DEMO]** Open a real PM folder, show the `CLAUDE.md` file, run one prompt that pulls from it. The aha moment for most people is realizing they can stop re-pasting context forever — the folder remembers.

---

### Slide 21 — MCPs: How Claude Reaches Into Your Other Tools

- **Model Context Protocol** — a standard way for Claude to talk to external systems.
- Install once, available across sessions.
- PM-relevant: Linear, Jira, Notion, Confluence, Slack, Figma, Google Drive, GitHub.
- The pattern: **find MCP → install → Claude can now see that system.**
- The payoff: *"What are my open Linear tickets tagged P0?"* just works. No copy/paste.

**Speaker notes:** Don't teach the protocol — teach the pattern. Find it, install it, it's there. The first time you ask "what are my open P0 tickets?" and Claude actually answers from live data, the no-copy-paste future clicks. Homework for after the workshop: install one MCP for the tool you live in most. That's it. One MCP, this week.

---

### Slide 22 — Your Job in This New World

- One operating mode. Three pieces of furniture.
- **Mode:** conductor, not soloist.
- **Edge:** technical instincts as the reviewing skill.
- **Stack:** folders + `CLAUDE.md` + MCPs.

**Speaker notes:** Close by re-grounding in the thesis from slide 2. The mode is the durable thing — tools will change. The technical depth is the moat. The stack is just how you express it in practice. This is the end of the conceptual portion — from here we move into the three workblocks where you'll put it into practice with your own work.

---

## Getting Set Up — Your First 10 Minutes

---

### Slide 23 — Section Divider: Onboarding Day One

- **Getting Set Up**
- *Your first 10 minutes hands-on.*

**Speaker notes:** Now we move from concept to hands. The next four slides are everything you need to be productive in this mode by the end of today — nothing exotic. A subscription, an editor, four MCPs, and a clear picture of what the first session feels like. We'll do these together so you leave the room with Claude Code already running on your machine.

---

### Slide 24 — Mental Model: Teammate, Not Autocomplete

- **Claude Code is a teammate, not autocomplete.**
- Treat it like onboarding a smart contractor on day one.
- *They need:* context, examples, your "always" and "never" rules, the right tools, samples of past work.
- *They give you:* judgment, questions, drafts to review — not finished work on turn one.

**Speaker notes:** The single biggest source of disappointment with Claude Code is wrong expectations. People expect autocomplete and get something stranger: a teammate. Autocomplete finishes your sentence. A teammate asks *why* you're writing the sentence, *who* it's for, and whether you've considered an alternative framing.

The contractor metaphor is the right calibration. On day one of a new contractor, you don't expect them to know your codebase, your customers, or your style. You give them docs, examples, a quick walkthrough, a clear ask — and you review their early work closely. That's exactly the relationship. The investment up front (CLAUDE.md, folder context, a clear prompt) pays for itself by the third turn.

If you find yourself frustrated, ask: *"what would I tell a new contractor right now?"* Almost always the answer is "more context."

---

### Slide 25 — The Setup Checklist

- The five things to do today:
  - **$20 Claude Code subscription** — covered by the Pro plan.
  - **An IDE** — install VS Code if you don't have one.
  - **Install Claude Code** — `npm install -g @anthropic-ai/claude-code`, then run `claude` in your terminal.
  - **A first project folder** — create one (even an empty one) and `cd` into it before launching Claude.
  - **Next.js scaffold (optional)** — `npx create-next-app@latest` if you'll prototype UI later. Don't worry about understanding it yet.

**Speaker notes:** Twenty dollars and twenty minutes — that's the literal price of entry. The Pro subscription is the unlock; without it Claude Code can't run.

VS Code is the safe default editor — if you're already on Cursor, fine, but don't switch just for this.

The install command is one line. The first time you run `claude` in a folder, it'll greet you and ask what you want to do. That's the moment people freeze — which is what the next slide is about.

Next.js is optional for today, but if you're going to prototype UI in Workblock 3, set it up now. Don't try to understand what it does — you don't need to. Claude does.

---

### Slide 26 — The MCPs to Install First

- The four PM-relevant MCPs to wire up day one:
  - **Figma** — *"look at this frame and write user stories"*
  - **GitHub** — *"what's open against this repo? what shipped this week?"*
  - **Google Drive + Docs** — *"find that PRD I wrote in March and update the success metrics"*
  - **Slack** — *"what did the team conclude in #product about pricing?"*
- Install once. Available across every session.

**Speaker notes:** These four cover roughly 80% of where PM context lives. Figma is your design source; GitHub is your engineering source; Drive/Docs is your written-artifact source; Slack is your discussion source. Wire all four and you've effectively given Claude the same browser tabs you have open all day.

Install order: start with whichever tool you already have the most stuff in. If your team lives in Slack, do Slack first — the first query that returns a useful answer (*"what did we decide about X?"*) is the moment the no-copy-paste future clicks.

Don't get cute about installing rarely-used MCPs on day one. These four. The rest can wait.

---

### Slide 27 — Reading the Loop: Thinking, Asking, Doing

- Claude Code shows you three states in the terminal:
  - **Thinking** — chewing on the prompt, planning the steps.
  - **Asking** — needs a decision or clarification from you. Answer in plain language.
  - **Doing** — reading files, writing files, running commands. Each action is approvable.
- First-run shape: *it asks → reads → writes → runs → you approve or correct.* Repeat.
- **The loop is the product. Stay in it.**

**Speaker notes:** New users get spooked by the terminal output. It looks like a lot. It isn't — it's three states, and once you can read them, everything else clicks.

When Claude is **thinking**, leave it alone. When it's **asking**, it genuinely needs you — don't reflexively say "yes to all," that's where bad runs come from. When it's **doing**, watch the actions stream by: "read X.md, write Y.md, run npm test." Each one is approvable. You can interrupt, redirect, or let it go.

The single most important behavior: stay in the loop. New users run one prompt, see something that doesn't match their head, and quit. Power users say *"no, actually try this instead"* and keep going. This is the iteration habit from slide 16 applied to terminal output. By the third or fourth session, the loop becomes invisible and you're just working.

---

## Workblock 1 — From PRD to User Stories

---

### Slide 28 — Section Divider: Workblock 1

- **Workblock 1: From PRD to User Stories**
- *Five raw interviews → a PRD, a design prompt, and user stories — in one session.*

**Speaker notes:** Now we put it all to work. This workblock takes you end-to-end through the most common PM workflow there is: raw research → spec → design input → engineering-ready stories. We'll do it in real time, together. Laptops open.

---

### Slide 29 — The Use Case

- **You have:** five user interview transcripts and a feature idea.
- **You need:** a PRD, a design doc, and engineering-ready user stories — by end of day.
- **The old timeline:** 1–2 weeks of synthesis, drafts, review cycles.
- **The new timeline:** one focused session — draft artifacts ready for human review.

**Speaker notes:** This is the canonical PM week-in-the-life problem: you sat through five user calls, you have a directional idea, and you're staring at a blank PRD template wondering where to start.

The old version of this workflow stretched across days. You'd transcribe (or skim) the interviews, take notes, find themes, draft the PRD, sit with it, get feedback, iterate, write user stories, hand to design and eng. The compression here isn't magic — it's all the same steps, but Claude is doing the typing and you're doing the directing and reviewing.

By the end of this workblock you'll have draft artifacts for each of the three deliverables, with clear places you'd refine before sharing.

---

### Slide 30 — The Flow: Five Steps

- **The journey:**
  1. Point Claude at the 5 interview transcripts → derive insights.
  2. Create a live PRD document → edit inline as it drafts.
  3. Ask for **CPO-style feedback** → revise.
  4. **UI prompt** for Google Stitch → generate design candidates.
  5. **User stories** → engineering-ready, linked to insights.

**Speaker notes:** Five steps, roughly 20 minutes live. Each step is a specific prompt pattern you can re-use for your own work — the workblock is as much about teaching the *patterns* as it is about producing the artifacts.

Quick orientation before we start: I'll keep this slide up during the demo so you can track where we are. The PRD lives in the folder we set up; the interview transcripts are already in `/research/interviews/`; CLAUDE.md has the company PRD template and personas pre-loaded. So the folder primitive from slide 20 is doing a lot of the work — Claude already knows the format and the customers.

---

### Slide 31 — Live Build, Part 1: Insights → PRD → CPO Feedback

- **Step 1 — Insights:** *"Read the 5 interviews in `/research/interviews/`. Pull the top 3 pain themes with verbatim quotes."*
- **Step 2 — Live PRD:** *"Open a new doc using the PRD template in CLAUDE.md. Draft sections 1–4 grounded in those themes."* → **edit inline as it writes.**
- **Step 3 — CPO pass:** *"You're a B2B CPO reviewing this PRD. Give me the three sharpest critiques and what to do about each."*

**Speaker notes:** **[DEMO BLOCK — ~8 min]**

On **Step 1**, point out: Claude reads all five transcripts at once. No one is opening Otter and copy-pasting quotes. Themes come back with verbatim quotes attached — those quotes are the proof you put in front of stakeholders later.

On **Step 2**, the move I want everyone to see is **editing inline as it writes**. Don't wait for the full draft, then redline. Stop it mid-section: *"the success metric here is wrong, it should tie to activation not signups."* Claude rewrites the section and keeps going. This is the orchestrator move in microcosm — direct mid-flight, don't wait and react.

On **Step 3**, the Socratic move from slide 15 in its natural habitat. Role-prompt as your CPO and ask for the three sharpest critiques. You'll see things in your draft you'd miss on a fresh-eyes pass.

---

### Slide 32 — Live Build, Part 2: UI Prompt + User Stories

- **Step 4 — UI prompt for Google Stitch:** *"Based on the PRD, write a Stitch prompt for the primary flow. Specify states, edge cases, and the design system constraints from CLAUDE.md."*
- **Step 5 — User stories:** *"Convert the PRD into user stories using our standard format. Link each story back to the insight that motivated it."*
- **You walk out with:** insights doc + PRD + design prompt + user stories — all in one folder, all reviewable, all editable.

**Speaker notes:** **[DEMO BLOCK CONTINUED — ~6 min]**

On **Step 4**, the design prompt is where the design/eng/PM boundary starts to blur in a good way. You're not asking Claude to design the UI. You're asking it to write the prompt that an AI design tool (Google Stitch) will use to generate candidates. Two layers of orchestration: you direct Claude, Claude directs Stitch. Show the resulting Stitch output if time allows.

On **Step 5**, the *"link each story back to the insight"* instruction is the secret. Most user stories float free of the research that motivated them — Claude can pin them back. When engineering asks "why this story?" you have a customer quote one click away.

Close the workblock by showing the folder structure: five files, one workflow, fully reviewable. That's the artifact you should leave with — not just the deliverables, but the **folder pattern**.

---

## Workblock 2 — Creating Your First Agent

---

### Slide 33 — Skills vs. Agents

- **Skill** = a packaged set of *instructions.* Nudges Claude toward the right steps.
  - "Format my messages to match X."
  - "Given a list of features, output user stories in Y format."
- **Agent** = a set of *tools* Claude can use at its discretion.
  - "Read my inbox this week — flag what's important to respond to."
  - "Look at this design and write a set of user stories."
- **In one line:** Skills shape the *how.* Agents grant the *what it can reach.*
- Rough test: *"Always do X this way"* → Skill. *"Go figure out X and come back"* → Agent.

**Speaker notes:** This is the foundational distinction for the rest of this workblock — people conflate them constantly, so spend a beat here and make it stick.

A **Skill** is a recipe. You're telling Claude: "when this kind of task comes up, here's the way I want it handled." Format conventions, templates, style guides, multi-step procedures. The skill doesn't *do* anything new — it makes Claude do the existing thing more consistently and to your taste.

An **Agent** is a worker with a toolbox. You're granting access to tools — read my inbox, search Slack, write to a file, fetch a webpage — and giving it room to decide how to use them. The agent reasons about which tool to reach for and when. That's the autonomy piece: not executing a recipe, but making judgment calls about what to do next given access to your stuff.

Both of the agents I'm about to show — **UX Prompter** and **Design to Stories** — are agents and not skills because they reach across sources, make decisions about what to look at, and return synthesized output. Neither would work as a Skill: there's too much "decide what to do next" baked in.

---

## Pacing notes

- **Opening + about + agenda (slides 1–4):** ~5 min — land the thesis, establish credibility in 60 seconds, preview the arc.
- **Part 1 / The Frame (slides 5–13):** ~18 min — heavy on framing and discussion. Slide 10 (TI-89) is the rhetorical center of gravity; give it room.
- **Part 2 / The Furniture (slides 14–22):** ~22 min — concrete, demo-friendly. Slide 20 (folders) gets a live demo. Slide 16 (iterate) is a tone-setting beat — keep it short and human.
- **Getting Set Up (slides 23–27):** ~12 min — laptops open, do it together. Slide 25 (checklist) and slide 26 (MCPs) are where people actually install things.
- **Workblock 1 (slides 28–32):** ~25 min — slide 30 (the flow) stays up during the demo. Slides 31–32 are the live build (~14 min combined).
- **Workblock 2 (slide 33+):** in progress — Skills vs. Agents is built; the example agents + live demo slides still to come.
- **Workblock 3:** not yet built — content captured in source notes.

## Source links

- Amazon eliminating job titles — [USA Today, Apr 23, 2026](https://www.usatoday.com/story/09olmoney/2026/04/23/amazon-eliminating-job-titles/89758545007/)
- Jeremie Guedj on the PM-to-Builder shift — [LinkedIn post](https://www.linkedin.com/posts/jeremieguedj_i-still-cant-believe-im-writing-this-as-activity-7426699982641979392-aqEf)
