---
title: "How I Use AI"
date: 2026-08-17
description: "How I configure agent-skills: keeping things harness-agnostic, strict operational rules, MCP servers, and repeatable skill pipelines."
tags: [ai, tooling]
---

Before AI (which I class as really kicking off around the time Anthropic
released their 4.6 model line) I had spent nearly 26 years _grinding_ and
_learning_ and working HARD as a professional software engineer. Since AI, the
world has become a very different place...

Now most chat around using AI for engineering seems to land on two extremes:
either people claiming agents will replace developers by next month, or complete
cynicism because a model botched a regex. Neither feels particularly helpful to
be honest.

I use coding agents every single day across multiple codebases. I don't treat
them like magical answers to everything, and I definitely don't let them dump
unvetted code into my repositories. For me, an agent is essentially a very fast,
enthusiastic senior\*\* engineer who happens to be a bit careless if you leave
them unsupervised. That means you need to help them by enforcing strict
boundaries, defining acceptance criteria, building software with test-driven
development, and massaging their communication output to be _focused_ and
_concise_, rather than just wall-of-text drivel slop.

> \*\*Up until probably the middle of 2026 I used to consider agents to be
> _junior_ engineers, but the quality of models has reached a stage now where
> they write better code than me. That's just a fact. Yes, I have better
> judgement on quality of code as far as readability, maintainability and very
> importantly... _clarity_. But the actual complexity of the code, and its
> structure, models nowadays have that nailed down.

All of these instructions and _guidance_ live in my [agent-skills] repo. In this
post we're going to take a look at what it includes, why, and how it's useful to
me (and potentially to others).

> [!NOTE]
> AI likes emojis. Guess what... so do I. Get over it 😂

## 🤔 Is AI something to be scared of or worried about?

Yes and no.

**Yes**, because Software Engineering is changing from being strictly tactical to
more strategic (we're all becoming Product engineers), and the reality is this
is going to have an effect on the job market and we're already seeing large
swathes of redundancies with long term unemployment to follow. That's a real
concern, and one I'm genuinely worried about. Hence I'm leaning HARD into AI to
make sure my processes and workflows are airtight and allow me to stay ahead of
the curve, and everybody else 🤞🏻😅.

**No**, because my _creativity_ has never been more satisfied! I have all sorts
of issues with different software, that in the old days I would have just
suffered with as I wouldn't have either the skill or the time or the motivation
to fix. Now... _anything_ is possible! Literally this morning, I realised an
agent harness extension I had built wasn't quite slick enough for me, I needed a
specific piece of functionality to exist for everything to be buttery smooth.
So, I opened up my agent harness and started prompting. 15 minutes later, the
problem was solved.

This is nuts. This is amazing. This is scary. It's all the things. The cat is
out of the bag, and it's not going back. So you might as well strap in for the
ride.

## 🔌 Engineering Around the Harness

There are only a handful of serious CLI agent harnesses out there: Claude Code,
Pi, OpenCode, Gemini CLI, and Copilot CLI. Each makes different architectural
trade-offs, and out of the box, none of them give you everything you want as an
engineer. Rather than settling for whatever a harness ships with, or complaining
about missing features, I treat them like any other tool in my stack: if there is
a gap in my daily workflow, I build what is needed to solve it.

I started this approach with OpenCode. I liked its initial promise, but it was
missing several capabilities I needed for serious work: prompt history search,
subagent cost tracking, and skill autocomplete. Rather than abandoning it, I
[forked it to fix a bunch of
issues](https://github.com/Integralist/opencode/blob/custom-features/FORK.md#changelog)
and implemented those features directly. I tried contributing them back
upstream, but with hundreds of PRs sitting stale and an unresponsive maintainer,
none of it got merged. It wasn't for lack of trying, but I quickly realised
OpenCode had too many architectural headaches under the hood and wasn't going to
work out long term.

So I moved over to the Pi harness instead. Pi gave me a much cleaner foundation
and a proper extension model, but I still wanted deeper capabilities like
subagent orchestration, persistent prompt history, richer status telemetry,
transcript highlighting, side conversations, inline skill argument hints,
declarative event hooks, prompt stashing, ghost-text prompt suggestions, and
in-place context shaking. So I built extensions for
all of them:

> [!WARNING]
> I'm a Go dev. Pi extensions are Typescript. So these extensions are totally vibe coded. Don't judge me.

- [pi-auto-model](https://github.com/Integralist/pi-auto-model)
- [pi-auto-suggest](https://github.com/Integralist/pi-auto-suggest)
- [pi-btw](https://github.com/Integralist/pi-btw)
- [pi-clean-view](https://github.com/Integralist/pi-clean-view)
- [pi-context-shake](https://github.com/Integralist/pi-context-shake)
- [pi-event-hooks](https://github.com/Integralist/pi-event-hooks)
- [pi-prompt-history](https://github.com/Integralist/pi-prompt-history)
- [pi-skill-argument-hints](https://github.com/Integralist/pi-skill-argument-hints)
- [pi-stash](https://github.com/Integralist/pi-stash)
- [pi-statusbar](https://github.com/Integralist/pi-statusbar)
- [pi-subagents](https://github.com/Integralist/pi-subagents)
- [pi-transcript-enhancer](https://github.com/Integralist/pi-transcript-enhancer)

### Stashing prompts with pi-stash

Let's take a moment to consider an extension like
[pi-stash](https://github.com/Integralist/pi-stash). How many times have you
typed out a detailed, multi-step prompt, only to realise you need to ask a quick
clarifying question or run an ad-hoc command first? Instead of cutting text to
the clipboard and praying you don't clobber it, pi-stash brings git-style
stashing to the prompt box: pressing `Cmd+Shift+C` shelves your in-progress
prompt to disk and clears the editor. Pressing `Cmd+Shift+C` again on an empty
prompt pops it right back, while `Cmd+Shift+L` pops open an interactive
fuzzy-search overlay to search, restore, or prune older stashed prompts:

![Fuzzy search overlay for stashed prompts in Pi](/assets/img/pi-stash.png)

### Hiding noisy output with pi-clean-view

I also wanted Pi to feel a bit less noisy while it was working. In Claude Code,
I'd already made a custom mod to keep useful progress visible without dumping
raw tool output into the terminal, so I built
[pi-clean-view](https://github.com/Integralist/pi-clean-view) to bring that
same focused experience to Pi. It hides tool calls and output behind a checklist,
with progress meters and status labels like "Needs you", "Stuck", and "All
done". Pressing `Ctrl+Spacebar` reveals all the hidden details in a floating
overlay whenever you need them.

![Pi Clean View checklist showing task progress](/assets/img/pi-clean-view.png)

### Adding declarative hooks with pi-event-hooks

A similar gap existed with lifecycle hooks. Claude Code supports declarative
shell hooks in JSON, making it easy to block dangerous commands, format files
after edits, or trigger desktop alerts. Pi has a powerful event API, but writing
a full TypeScript extension just to run a one-line bash script is overkill for
most people (but not me 😅). I built
[pi-event-hooks](https://github.com/Integralist/pi-event-hooks) to bring
declarative JSON hooks to Pi. It maps Pi and Claude Code events to shell
commands. Hooks can block risky calls, change arguments, or run formatters
after a tool completes, without separate extensions.

### Searching prompt history with pi-prompt-history

Then there's prompt history. Claude Code keeps a persistent, searchable
history across sessions, so you can easily pull up prompts you ran earlier.
In Pi, arrow history is scoped strictly to the active session. The second you
start a new session or switch branches, you're back to retyping past prompts,
slash commands, or shell invocations from memory. To fix that, I built
[pi-prompt-history](https://github.com/Integralist/pi-prompt-history). It
brings readline-style `Ctrl+R` reverse-search across the active session, the
current project, or all historical sessions in `~/.pi/agent/sessions/`. It
normalises expanded skills, deduplicates repeated prompts, and drops the
match straight back into the editor.

![Pi Prompt History showing my session prompt history](/assets/img/ai-prompt-history.png)

### Suggesting the next prompt with pi-auto-suggest

The same applied to Claude Code's suggestion mode. Claude Code predicts your
next prompt once a turn settles, which takes friction out of repetitive or
multi-step workflows. Pi didn't have that out of the box, so I built
[pi-auto-suggest](https://github.com/Integralist/pi-auto-suggest). It inspects
the conversation and any active skill context using the cheapest fast model
available, then renders muted ghost text
in the prompt bar. Hitting `Tab` or `Right Arrow` accepts it, `Escape` clears
it, and typing anything else simply overrides it.

![Pi Auto Suggest showing me a recommended next prompt](/assets/img/pi-auto-suggest.png)

The reality of extending harnesses, though, is that there is no cross-harness
standard for runtime plugins. When you write a TypeScript extension for Pi or
patch behaviour in OpenCode, you are writing against that runtime's bespoke
APIs. If you switch harnesses later down the road, that glue code has to be
adapted. Building custom extensions is worth the effort for daily ergonomics,
but it means you shouldn't tie your core intelligence or prompts to any single
runtime.

## 📐 Standardisation

What *can* be standardised, however, is the actual intelligence: the prompt
logic, workflows, and operational conventions. The
"[Skills](https://agentskills.io/)" format gives us a portable way to do that.
By keeping the core skills and conventions strictly harness-agnostic, the way I
actually _work_ isn't locked into Pi, Claude Code, or anything else (even if
some of the _niceties_ of the UI experience I've developed are).

Here's a simplified view of my [agent-skills] repo structure:

```txt
.agents/                            # Canonical skills + conventions
├── AGENTS.md                       # Shared operational conventions
└── skills/                         # Canonical skills (1 dir per skill)
    └── shared/                     # Shared formats and policies

.claude/                            # Claude Code adapter
├── CLAUDE.md                       # Pointer to ~/.agents/AGENTS.md
├── rules/                          # Auto-generated path-scoped rules
└── skills -> ../.agents/skills     # Symlink to canonical skills

.pi/agent/                          # Pi harness configuration
├── settings.json                   # Defaults, models, and packages
└── themes/nord-contrast.json       # Custom theme

mcp/google-workspace/               # Bundled Google Workspace MCP server
```

The core directory is `.agents/skills/`. Every skill is written using generic
instructions ("prompt the user", "spawn a subagent", "read the file"). Claude
Code gets access via a symlink, while Pi or Gemini CLI load them straight from
`~/.agents/skills/`.

To stop skills turning into bloated, harness-specific walls of text, I enforce
strict authoring rules via
[writing-for-agents](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/writing-for-agents/SKILL.md)
(I also wrote
[skill-rewrite](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/skill-rewrite/SKILL.md)
after discovering what a poor job I had done with some of them 😅) to keep each
skill short enough to read in one pass. Recently I went through and trimmed out
a lot of over-prescriptive fluff (textbook basics, starter scripts, and rigid
turn-by-turn scripts) so the house conventions and hard guardrails stay obvious,
while rare fallbacks sit in conditional reference files. Cross-skill calls also
use explicit `read and follow` links rather than bare names, so every harness
knows when to load another skill. It's important to realise that, yes, in our
upcoming near future, agents are reading everything instead of us, but it's
important for us to understand EXACTLY what we're asking of those agents and
it's often too easy to just ask an agent "hey, create a new skill to do X"
without keeping tight reins on what is being produced.

> [!TIP]
> **Remember:** Every unmonitored input and output is a token. \
> That means not only time wasted, but more importantly money spent 💸

Each skill has a `description` field. The name is very misleading, as it tells
an agent _when_ to load the skill, not _what_ it does. So you have to be careful
with how you describe your skills to ensure one doesn't overlap another.

When several skills need the same guidance, I like to keep shared formats
together in `.agents/skills/shared/`. Related workflows can then reuse the same
guidance instead of drifting apart.

Claude Code has a nice feature not found in any other harness, which is
path-scoped rules in `.claude/rules/`. I mimic that feature by having
`conventions-*` skills that describe conventions for different types of files and
then generating the equivalent Claude Code 'Rules' from my canonical skills.

Claude Code also supports an `argument-hint` field in skill frontmatter. If you
look at my
[talking-points](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/talking-points/SKILL.md)
skill you'll see it has `argument-hint: "[--edit] [--days N]"`. Every skill
that takes flags, targets, mode toggles, or `[steering]` now declares
`argument-hint` and keeps it in sync with the skill body. Most skills
standardise on `--flag` or `--key[=<value>]` inputs bound with `=` and
`[steering]` as the sole optional positional argument (plus `#<...>` hints for
GitHub issues and PRs), and prefer noun-first naming like `pr-open`,
`pr-monitor`, and `pr-merge` so related workflows sit together alphabetically.
In Claude Code, when you type the slash command you'll see the arguments
presented as options.
Pi does not display these hints natively, so I wrote
[pi-skill-argument-hints](https://github.com/Integralist/pi-skill-argument-hints)
to fill the gap. It reads the same field and shows the hint beside the cursor
after `/skill:<name>`, hiding it as soon as I type an argument or a space.

For permissions, `allowed-tools` now permits only strictly read-only commands or
exact non-destructive calls (no wildcarded dual-purpose entries like
`git branch:*` or `gh pr:*` that could let mutating flags slip past prompts).
Commits, pushes, and PR edits stay governed by normal runtime permissions. To
catch regressions before anything ships, `make check-skills` runs a
zero-dependency linter
([check-skills.mjs](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/scripts/check-skills.mjs))
across every skill, checking frontmatter keys, the 500-line body cap, trigger
descriptions, and any unsafe `allowed-tools` patterns. The repo is also MIT
licensed now, with `metadata.source` and `metadata.source-status` fields
pinning adapted skills back to the upstream commits they came from.

Because writing a skill is only half the battle, I also added a feedback loop
to keep them honest as models improve:

- [**papercut-log**](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/papercut-log/SKILL.md):
  When an agent hits a broken CLI flag, silent error, or stale instruction, it
  appends a one-line summary to `~/.agents/papercuts.jsonl` and carries on with
  the task. Later, running
  [durable-rules](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/durable-rules/SKILL.md)
  with `--papercuts` groups recurring friction so I can turn it into fixes and
  regression tests.
- [**eval**](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/eval/SKILL.md):
  Now includes a blind ablation mode (`--ablate`) that runs paired sandboxes
  with and without a skill (or against an earlier commit) and hands anonymised
  transcripts to a grader. That tells me whether a skill still beats the bare
  model or is ready to trim or retire.

Although I typically only really use the Pi harness now, I like to keep my
agent-skills working across multiple harnesses, and so my repo has a handy
installation script (`make install`) that synchronises everything. It also uses
[scripts/op-inject.sh](https://github.com/Integralist/agent-skills/blob/main/scripts/op-inject.sh)
to inject 1Password secrets for API keys and MCP configs at install time. If
1Password isn't signed in, it quietly skips those injections instead of blowing
up.

## 🌐 MCP & Wiring Up Context

Agents are only as useful as the context you feed them. I use a handful of MCP
servers to bridge the gap between local code and the tools I use every day:

- **Google Workspace MCP**: Bundled locally in `mcp/google-workspace/` (an
  unmodified build of upstream `gemini-cli-extensions/workspace`). Gives the
  agent secure access to Calendar, Drive, Docs, Sheets, and Gmail via local
  OAuth.
- **Atlassian MCP**: Connects to Jira and Confluence using the modern MCP
  Streamable HTTP transport via `mcp-remote` with `--transport http-only`.
- **Language Servers (`gopls`)**: Supplies real-time compiler diagnostics and
  symbol definitions directly to the agent.
- **Context7**: Live documentation indexing and retrieval for up-to-date
  third-party libraries.
- **Slack MCP**: Searches public channels, team channels, and DMs to retrieve
  conversations, decisions, and recurring friction for talking-points.

> [!NOTE]
> All sensitive endpoints and API keys are injected dynamically via 1Password
> CLI templates (`.claude.json.tmpl`, `.copilot/mcp-config.json.tmpl`), ensuring
> no secrets ever leak into version control.

## 📜 Ground Rules (Stop the Fluff)

Left to their own devices, agents default to people-pleasing. They apologise
constantly, churn out paragraphs of filler, and edit files nobody asked them to
touch. My global AGENTS.md sets boundaries so I don't have to have that argument
every session.

### 💬 1. Communication and Tone

- **Cut the sycophancy:** Drop the "_I would be delighted to help with that!_"
  nonsense. Lead with the direct answer, and trigger
  [clarify](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/clarify/SKILL.md)
  before guessing when a request is under-specified.
- **Keep it brief:** Shortest complete response wins. Cap lists at around five
  items and group them by priority (see also my
  [voice-adhd](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/voice-adhd/SKILL.md),
  [voice-product](https://github.com/Integralist/agent-skills/blob/66f3a0c79e8f2c96272e0f963c0833b3b693ebf4/.agents/skills/voice-product/SKILL.md),
  and
  [summarize](https://github.com/Integralist/agent-skills/blob/9f22354a678647cdb80b9d5792f5fbf6038721d6/.agents/skills/summarize/SKILL.md)
  skills).
- **Bound the steps:** If a task takes multiple steps, number them upfront so I
  know where we are. My
  [pi-transcript-enhancer](https://github.com/Integralist/pi-transcript-enhancer)
  extension parses progress labels (like `Step X/Y: <summary>`) and renders them
  as high-contrast gold blocks in the TUI, keeping long sessions scannable at a
  glance without modifying the raw message sent to the model.
- **No robotic fluff:** Drop literary flourishes. Keep the tone warm and
  plainspoken.
- **Load-bearing emoji only:** Emoji are fine if they signal status faster than
  words (✅ pass, ❌ fail, ⚠️ caution). Otherwise keep them out of running
  prose and code (but for my own blog, it's a free for all! 😄).

### 🧪 2. Engineering Discipline & TDD

- **Strict TDD:** No production code without a failing test first. Stub first,
  prove failure on assertion (not compilation failure), write the minimum code to
  pass, and delete assertions that survive an inverted requirement (see also my
  [go-testing](https://github.com/Integralist/agent-skills/tree/main/.agents/skills/go-testing)
  skill).
- **Simplicity over layers:** I prefer solving problems by removing components
  rather than stacking abstractions or wrapper functions (see my
  [code-module-design](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/code-module-design/SKILL.md)
  skill, whose `--review` mode runs an explicit deletion test for pass-through
  wrappers and inspects owned companion packages read-only across workspace or
  same-org checkouts instead of treating internal library seams as fixed walls).
- **Cite actual sources:** Never guess an API signature or config header from
  vague memory. Cite the file and line number
  (`internal/parser/frontmatter.go:42`), or explicitly flag it as an unverified
  assumption.

### ✋ 3. Sceptical Code Edits

- **Ask before editing:** An inquiry is just an inquiry, not an open invite to
  start hacking on files. The agent has to propose the diff in chat and wait for
  approval before running edit tools.
- **Summarise large diffs:** Anything over 40 lines gets a one-line summary
  first, rather than dumping a massive wall of code into chat unprompted.

## ⚙️ The Skill Pipeline: How Work Actually Gets Done

A common mistake is asking an agent to "build feature X" in a single prompt.
That almost always produces over-engineered junk (and a massive headache to
debug). Instead, I break work down into a pipeline of smaller, specialised
skills.

```txt
Product track:     pdd (project → discovery → design) ──┐
                                                        ├── architect (research → grill → spec → plan) → to-tasks → next-task / next-slice
Engineering track: architect (bootstrap) ───────────────┘
```

## 🕵️ Phase 1: Interrogation

Before touching code, the idea needs stress-testing.

- [**clarify**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/clarify/SKILL.md):
  Auto-triggers before guessing whenever a prompt leaves room for doubt. It
  checks the rawest artifacts first, disambiguates candidate problem shapes, and
  prefers external pass/fail checks with suggested defaults.
- [**grilling**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/grilling/SKILL.md)
  (and
  [grill-me](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/grill-me/SKILL.md),
  [grill-with-docs](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/grill-with-docs/SKILL.md)):
  Puts the idea through an adversarial interrogation. The agent settles
  empirical questions by inspecting code or running experiments first, then
  relentlessly challenges your assumptions, edge cases, and architecture choices
  across the design tree.
- [**perspectives**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/perspectives/SKILL.md)
  &
  [**decide**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/decide/SKILL.md):
  Evaluates alternatives through structured lenses (risks, benefits, costs) and
  runs a short adaptive interview plus a fresh contrarian pass to produce a
  durable decision memo or ADR (Architecture Decision Record).
- [**consensus**](https://github.com/Integralist/agent-skills/blob/6c2e03762eb5b759406b6e19f9cb0f188ee33852/archive/skills/consensus/SKILL.md) (archived):
  Drives cross-model debate through gated discussion rounds, preserving healthy
  dissent when evaluating high-stakes architectural choices.
- [**arena**](https://github.com/Integralist/agent-skills/blob/6c2e03762eb5b759406b6e19f9cb0f188ee33852/archive/skills/arena/SKILL.md) (archived):
  Runs parallel candidate attempts across multiple models for tricky pieces where
  a single shot risks locking in the wrong shape. It scores candidates against a
  concrete rubric via an independent cross-judge, picks a base, and borrows the
  best bits from the runners-up.

## 📐 Phase 2: Architecture and Planning

Once an idea survives the initial interrogation, it needs structuring. But not
all work starts from the same place. Some initiatives are cross-functional,
needing agreement between Product and Engineering on scope, milestones, and
system design. Others are purely engineering-led problems where we already know
we need to build something, but need to research the shape and plan the work.

My setup splits this into two distinct tracks: pdd for cross-functional
initiatives, and architect for engineering-led features.

### Cross-functional planning with PDD

When Product and Engineering need to agree before anyone touches code, I use
[pdd](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/pdd/SKILL.md)
(Project, Discovery, Design). It treats governance as a series of three
explicit, human-in-the-loop approval gates:

1. **Project (project.md):** Agrees on what the initiative actually is, why
   it matters, and when milestones should land.
2. **Discovery (discovery.md):** Evaluates solution directions and trade-offs
   for a milestone without committing to implementation details.
3. **Design (design.md):** Documents the approved system-level architecture
   thoroughly enough for Product, Engineering, and reviewers to sign off.

Unlike most skills that run to completion, PDD stops at each approval gate.
It will not advance to Discovery until Project is approved, or to Design until
Discovery is signed off.

The design document is not an implementation plan. It explains the approved
system solution, not how an engineer will divide the work into pull requests.
Once approved, PDD hands off to
[architect](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/architect/SKILL.md)
at the research stage, without repeating project setup. That approved design
then carries into engineering, rather than creating a second set of competing
requirements.

### Engineering-led planning with architect

When an initiative is driven by engineering, the three-stage product
governance dance is overkill. That is where architect comes in.

PDD handles cross-functional approvals. Architect coordinates engineering
delivery through seven steps:

1. Bootstrap the project rules with
   [agents-md](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/agents-md/SKILL.md)
   so `AGENTS.md` is canonical and current.
2. Clarify the idea with
   [clarify](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/clarify/SKILL.md)
   if it is under-specified, and spin up a sibling worktree with
   [worktree-create](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/worktree-create/SKILL.md)
   when working on disk rather than in `--github` mode.
3. Research the problem with
   [research](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/research/SKILL.md),
   then stress-test it with
   [grill-with-docs](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/grill-with-docs/SKILL.md).
4. Write the functional spec with
   [to-spec](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/to-spec/SKILL.md),
   scaling independent critique (checked against cited records) to non-trivial
   specs and pruning only if revisions add bloat.
5. Plan the work with
   [to-plan](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/to-plan/SKILL.md),
   then record genuine architectural decisions with
   [to-adr](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/to-adr/SKILL.md).
6. If the work did not start from an approved PDD design, offer a PRD with
   [to-prd](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/to-prd/SKILL.md).
7. Hand off to execution.

### The engineering handoff: specs, plans, and tasks

Regardless of whether an initiative starts in pdd or architect, both tracks
converge on the same engineering delivery pipeline. The working documents live
under `projects/<yyyy-mm-dd>-<slug>/`, or as [Root Issue
Artifacts](https://github.com/Integralist/agent-skills/issues/24) when I choose
GitHub mode:

- **intent.md (when needed)**: Keeps the original request out of the spec's
  way. I preserve source wording and record later clarifications separately,
  including which decisions are agreed or still proposed. The spec links to it
  from Development Brief, and the spec/plan coverage checks read it rather than
  relying on a summary of the chat. It sits beside the spec on disk, or becomes
  its own Root Issue Artifact in GitHub mode. If a stable source already does
  the job, I link that instead. This isn't another mandatory planning stage.
- **to-spec,
  [spec-delta](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/spec-delta/SKILL.md),
  &
  [spec-rewrite](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/spec-rewrite/SKILL.md)**:
  to-spec writes spec.md with user stories, Gherkin acceptance criteria,
  and testing seams. Current truth lives in `docs/specs/<capability>.feature`
  and is validated in CI; whenever a change alters existing behaviour,
  to-spec and spec-delta record a "Behavioural Delta" against the pinned
  baseline (requiring spec validation before committing) so the project keeps
  the history while the living spec moves on. When existing Gherkin gets
  cryptic, spec-rewrite runs a bounded loop with a blank-slate newcomer
  subagent (withholding code diffs and implementation notes) to tighten wording
  while keeping bound Godog or acceptance step definitions aligned.
- **to-plan**: Breaks the specification (or a session's discussion when a spec
  isn't needed) into vertical implementation slices (plan.md) with `Blocked by`
  dependencies, exact `Consumes`/`Produces` interface signatures, verifiable
  outcome milestones (`M1.1`, `M1.2` rather than step-by-step tasks), and PR
  delivery groupings.
- **to-tasks**: Compiles a single plan slice just-in-time against live code
  into a mechanical, TDD-shaped task list (tasks.md or tasks-slice-N.md)
  with verbatim stubs, failing tests (red), implementations (green),
  runnable verification commands, `Supports:` links back to plan milestones, and
  a closing integration task that runs the slice's Gherkin scenarios without
  mocks.

I want these documents to make sense to someone who wasn't in the chat.
[voice-product](https://github.com/Integralist/agent-skills/blob/66f3a0c79e8f2c96272e0f963c0833b3b693ebf4/.agents/skills/voice-product/SKILL.md)
now applies throughout the spec and plan, including Implementation Decisions
and Notes, rather than just the user stories. The technical explanations should
tell me what a decision means for the person using the system. Plain English
doesn't mean quietly dropping a security rule.

For longer Implementation Decisions, I prefer a clear summary followed by a
`<details>` block for exact fields, error tables or supporting rationale. The
expanded explanations use the same voice; scope, unresolved risks and acceptance
criteria stay visible, and reviewers still read the detail. I've also kept spec
and intent metadata in small tables, so status and authorship don't become
another paragraph to decode.

### Stress-testing tricky designs with state models and TLA+

Gherkin scenarios are great for pinning down concrete examples you already have
in mind, but they only test the paths you thought to write. Once a design has
retries, timeouts, concurrent requests, or security-sensitive handoffs (like a
revoked token racing an in-flight request, or a payment retry firing after a
lost reply), the nasty bugs usually hide in an event ordering nobody pictured.

To catch those before writing code, I use a two-tier check via
[STATE-MODEL.md](https://github.com/Integralist/agent-skills/blob/2893134953bbfb9a80dc76d330ef4db9285a40cd/.agents/skills/shared/STATE-MODEL.md)
(triggered from grill-with-docs, pdd, to-spec, to-plan, and
systematic-debugging):

1. **Tier 1 (Python, default):** For smaller state machines, the agent writes a
   throwaway Python script using only the standard library to walk every
   reachable state up to a cap. It flags broken rules and places where work can
   get stuck, with zero extra dependencies.
2. **Tier 2 (TLA+ and TLC):** When a design involves distributed actors,
   dropped or reordered messages, crash recovery, or guarantees that something
   must eventually finish, it escalates to
   [tla-model](https://github.com/Integralist/agent-skills/blob/2893134953bbfb9a80dc76d330ef4db9285a40cd/.agents/skills/tla-model/SKILL.md).
   TLA+ (Temporal Logic of Actions) is a language for describing how a system
   moves from state to state without getting bogged down in code details. TLC
   is its model checker: it explores the possible event orderings in a small,
   bounded version of the model and hands back the exact sequence of steps that
   broke a rule.

The two pieces complement each other nicely. The model checker hunts down the
weird failure path; I then turn that trace into a plain-English Gherkin
scenario in the spec so the real code has to prove it handles the case.

One practical wrinkle: TLC runs on Java, and I'd rather not force a local JDK
onto everyone's machine. The skill checks for an existing repo setup first,
then tries isolated Java through
[mise](https://github.com/jdx/mise) or a disposable Docker container. If
neither is available, it falls back to the Python check and flags what went
unchecked instead of leaving unverified TLA+ files sitting around. Scratch
models live in `/tmp/` and get binned by default, though the skill can persist
them under `docs/models/` or `projects/<project>/models/` when a core protocol
is worth re-checking in CI.

### Automating the handoff with execute-plan

Until now, I've described a manual loop: run to-tasks for a slice, then start
[next-task](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/next-task/SKILL.md)
or
[next-slice](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/next-slice/SKILL.md),
and repeat. It works, but I'm the one joining the steps up and keeping track of
what comes next.

[execute-plan](https://github.com/Integralist/agent-skills/blob/4601fe188be2b7a4001c40197eb533491f01570d/.agents/skills/execute-plan/SKILL.md)
turns that choreography into one coordinated workflow. I give it an existing
plan and keep my main conversation as the coordinator so its context window
lasts the whole plan. For each unblocked slice, a premium subagent follows
to-tasks to write the task list against live code, and a cheap subagent
implements one task at a time (both staying on the session's provider and
changing only the model and effort). The coordinator inspects each diff, runs
the checks, diagnoses failures, and commits verified tasks before moving on. It
accepts each slice against its milestone outcomes (running a read-only review on
risky slices), finishes with a requirement-by-requirement audit against the plan
and spec, and logs task-to-commit mappings in execution.md so resuming never
depends on chat history.

The value isn't handing decisions to a cheaper model. It's avoiding the manual
skill-to-skill handoffs while keeping verification and acceptance with the
coordinator. A verification agent checks the output against my `conventions-*`
standards so I don't have to hand-hold every line of code, though when I'm
working manually I still like to tweak small things to match my preferences. In
practice, those are minor syntax or style adjustments rather than flaws in the
code or the planned approach. Letting the task loop finish, reviewing the final
diff and commit list, and nudging any small edits before deciding whether to
push or open a PR makes the whole flow much faster
for me.

By default it confirms the setup and asks when design questions come up (and
creates a sibling worktree via `worktree-create` if you start on `main` or
`master` in the main checkout). Passing `--auto`
(`/skill:execute-plan --plan=<path> --auto`) lets it run unattended through all
slices and the final audit, logging each non-trivial decision in execution.md. Both modes still stop hard if staging is unsafe, three fixes
fail on the same problem, the worker model can't be verified, the provider runs
out of credits, a commit would land on `main`/`master` without approval, or the
PDD Design isn't approved. It never pushes or opens PRs, and I can still run the
individual skills manually whenever I want to stay closer to each step.

### Moving planning into GitHub Issues

Keeping everything in `projects/<yyyy-mm-dd>-<slug>/` on disk works well, but it
does have a few annoying side effects. Every feature ends up generating half a
dozen working files (README.md, spec.md, plan.md, tasks-slice-1.md,
execution.md) that sit in your working tree, pad out pull request diffs with
hundreds of lines of planning prose that reviewers have to scroll past, and
need a bookkeeping commit at the end just to shuffle the folder into
`projects/completed/`.

To give myself a cleaner option, I added an opt-in GitHub Issues backend
([PR #33](https://github.com/Integralist/agent-skills/pull/33), dogfooded
through [Issue #24](https://github.com/Integralist/agent-skills/issues/24)).
Passing `--github` or an issue reference (`/skill:architect --github`,
`/skill:to-plan --source=#24`, `/skill:next-slice --plan=#25`) switches the
skills over to a shared
[GITHUB-ISSUES.md](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/shared/GITHUB-ISSUES.md)
protocol while leaving the on-disk workflow untouched as the default. Once a
project is tracked in GitHub Issues (active in the session, referenced in
`Execution-Plan: #<n>` commit trailers, or matching an open `project` issue),
planning, execution, and PR skills pick it up automatically without needing
`--github` on every call. Because each skill only has a single conditional
pointer line, normal on-disk runs don't pay a single extra token for the GitHub
instructions.

GitHub Issue Artifacts and Sub-Issues give this workflow a three-level
structure. Durable specs, ADRs, and the glossary stay in Git; project work
lives in related issues:

1. **Root project issue:** Acts as the project index and holds shared project
   documents.
2. **Slice issues:** Sit under the root issue and follow the same newcomer-friendly
   `Problem` / `Solution` layout, 1 to 3 single-fact `Notes` bullets, and
   collapsed `<details>` drawers for technical metadata and milestones.
3. **Task issues:** Sit under a slice with the same scannable summary above the
   fold and implementation and verification details tucked into `<details>`.

I've tightened the Root Issue description too: it is a navigation page, not a
second spec or a running project diary. A short summary and the next action,
with one named owner, belong near the top. Artifact purposes and statuses stay
short; detailed requirements and history stay linked in their own artifacts.
Current blockers and approval gates remain visible, and Root and Slice issues
stay synced whenever tasks are compiled, artifacts change, or slices close.

![GitHub Root Issue showing nested Slice and Task sub-issues alongside spec.md and plan.md Issue Artifacts](/assets/img/github-issues.png)

Compared to editing local Markdown files, the execution loop is much cleaner
and more token-efficient. Instead of an agent re-reading and rewriting a bulky
tasks-slice-1.md file on disk just to tick a checkbox, each task and slice is
a self-contained issue packet. As soon as a task passes its test-first checks
and is committed locally, the agent posts the BUILD-ITEM.md verification
evidence table as a comment and closes the task issue (`gh issue close`).

![Task sub-issue closing comment showing the verification evidence table](/assets/img/github-verification.png)

Closing each task automatically updates the parent slice's `3 of 3` progress
ring in the GitHub UI and clears the red `Blocked by` badge on the next task.
Once all tasks in a slice pass ACCEPT-SLICE.md, the slice sub-issue closes
locally too, so the next run of next-slice or execute-plan can query
`gh issue view` and immediately see which slice is up next. Meanwhile, the Root
Project Issue stays open while the code is in review and closes automatically
when the pull request (`Closes #24`) merges to `main`, leaving your Git history
containing only the actual code, tests, and durable specs.

## 🔨 Phase 3: Building (Small, Mechanical Slices)

With tasks compiled, execution becomes fast and predictable.

- **next-task & next-slice**: Both work in the main thread on a "moderate" model
  tier using a shared test-first procedure (BUILD-ITEM.md), whether running from a
  compiled task list or directly from plan milestones (and spinning up a sibling
  worktree first if you start on `main` or `master` in the main checkout).
  next-task builds and verifies the next ready item, while next-slice works
  through an entire slice, verifies every milestone outcome against the full
  test suite, and offers one commit at the end.
- **`conventions-*` & go-testing**: Enforces strict language conventions
  ([conventions-go](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/conventions-go/SKILL.md),
  [conventions-make](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/conventions-make/SKILL.md),
  [conventions-python](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/conventions-python/SKILL.md),
  [conventions-sql](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/conventions-sql/SKILL.md),
  and others) and testing discipline (table-driven tests, `t.Context()`, bounded
  waits, public API testing, [godog](https://github.com/cucumber/godog) Gherkin
  acceptance test wiring, and zero unkeyed struct literals). `conventions-make`
  standardises Makefiles around noun-first targets (`go-*`, `ci-*`, `tools-*`),
  `checkmake` linting, and pinned tool versions, while `conventions-go` and
  `conventions-python` require inline "why-comments" on non-obvious invariants
  (such as shallow copies before mutation or ordering constraints) so future
  edits don't strip them out. During builds, `BUILD-ITEM.md` now runs repo
  format and lint targets alongside tests.
- [**unslop**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/unslop/SKILL.md):
  Auto-triggers when prose sounds stiff or robotic, stripping AI tells,
  puffery, and machine cadence (without banning literal technical terms) to
  restore an authentic human voice.
- [**cleanup**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/cleanup/SKILL.md):
  Runs a background audit hunting for AI-generated clutter, dead code, and
  unnecessary abstractions.
- [**precedent**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/precedent/SKILL.md):
  Audits newly written code against existing conventions in the codebase, flagging
  any inconsistencies in naming, error handling, or API signatures.

## 🧐 Phase 4: Sceptical Review

Reviewing code with AI works both ways: having agents review code, and
critically evaluating the feedback agents give you.

- [**code-review**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/code-review/SKILL.md):
  Gathers the diff and intent documents (`Execution-Plan` commit trailers, active
  project specs and plans, and living specs in `docs/specs/`), then runs parallel
  subagents across up to five profiles (behaviour and tests, security, reliability
  and rollout, maintainability and conventions, plus spec and plan adherence).
  On behavioural changes (skipping pure docs or formatting diffs), it also
  launches `is-it-safe` as a separate read-only adversarial safety reviewer,
  preferably on a different frontier model on the same provider. When a diff
  adds or reshapes modules, interfaces, seams, wrappers, or structural tests,
  it spins up a dedicated read-only module-design reviewer too, loading
  code-module-design to run the deletion test on pass-through wrappers and
  requiring demonstrated cost before any finding survives verification.
  Whenever a diff adds or edits `.feature` files or Gherkin acceptance criteria,
  it spawns a separate blank-slate newcomer spec reviewer too (given only the
  changed Gherkin and glossary, no code diffs) and hands approved clarity fixes
  to spec-rewrite. Parallel
  read-only verifier subagents then challenge every finding and drop anything
  they can't prove. Every reviewer and verifier runs on the session model or
  better, because a missed defect costs more than the tokens.

  If I already have feedback from a reviewer or a static analyser, I use
  `--feedback` instead of running another review. The skill checks whether
  each claim holds up against the code, treating reachable auth bypasses,
  integrity loss, and DoS issues as real impact. If a suggestion is rubbish,
  reject it with proof.

- **council**: Sometimes you want a genuine second opinion from models outside
  the one you are already talking to. Unlike the harness-agnostic skills in
  `.agents/skills/`, council lives under `.pi/agent/skills/council/` because it
  relies on pi-subagents to run a read-only review in parallel across three
  providers (GitHub Copilot, Google Vertex, and Amazon Bedrock). It inspects the
  active session model and always picks a different model per provider, disables
  fallback so missing models fail loudly, and hands every subagent the exact
  same diff snapshot (using the same PR, branch, or uncommitted targets as
  code-review). If Bedrock SSO needs refreshing, it kicks off Copilot and
  Vertex quietly in the background while you run
  `aws sso login --profile=bedrock`, then verifies every claimed defect against
  the actual files before synthesising where the models agree, where they
  disagree, and any provider gaps.

  ![Pi Council running multi-provider code review subagents](/assets/img/pi-council.png)

- [**is-it-safe**](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/is-it-safe/SKILL.md):
  Rather than a full code review, this runs a merge-and-deploy risk check
  tracing up to five independent material risks across four lenses (runtime and
  data, deploy and rollout, specs/tests/CI, and scope/trust boundaries). It
  tests each candidate path (trigger, changed behaviour, blast radius, and
  safeguards), audits changed Gherkin specs with spec-rewrite, and gates `HOLD`
  verdicts on activation and practicality before returning a clear verdict
  (🟢 `PROCEED`, 🟡 `HOLD`, 🔴 `STOP`). It catches nasty blast-radius surprises
  so changes ship safely without relying solely on green tests.

- [**explain-code**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/explain-code/SKILL.md):
  Not every question about a PR or diff is a request for a review. Sometimes I
  just want to understand what changed, why it matters, and how it fits into an
  unfamiliar system. Using the same shared
  [NEWCOMER-NARRATIVE.md](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/shared/NEWCOMER-NARRATIVE.md)
  structure as pr-open, it links defined systems and terms straight to their
  GLOSSARY.md headings (written in voice-product prose via domain-modeling) or
  opens with plain-words glosses, walking newcomers through one concrete
  `Problem` / `Solution` example with a diagram when there's a useful flow to
  show and references to the sources. Because terminals that auto-render
  `mermaid` fences hide the raw code,
  [conventions-mermaid](https://github.com/Integralist/agent-skills/blob/80be69967bdfadfde3dc46b19cfad32367bb1f41/.agents/skills/conventions-mermaid/SKILL.md)
  defines a shared "Show in chat" rule used across explain-code, summarize,
  show-me, code-graph, and code-module-design: output the Mermaid source
  inside a fenced `text` block so it stays copyable, followed by a clickable
  `mermaid.live` link built with
  [mermaid_live_url.py](https://github.com/Integralist/agent-skills/blob/80be69967bdfadfde3dc46b19cfad32367bb1f41/.agents/skills/conventions-mermaid/scripts/mermaid_live_url.py).
  It explains behaviour and purpose rather than hunting for defects or
  judging whether a change should merge. For a PR, it can also propose a
  rewritten PR description or draft a clarification comment for the author,
  though posting needs separate approval (see also my
  [wait-what](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/wait-what/SKILL.md)
  skill).

### 🧭 Choosing the Right Analysis Skill

Different engineering problems call for different analytical lenses:

| Skill            | Use when                                                                              | Primary output                                             |
| ---------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **perspectives** | Brainstorming or running a "what are we missing?" pass                                | Multi-perspective analysis                                 |
| **decide**       | Choosing between consequential engineering options                                    | Durable decision memo / ADR                                |
| **precedent**    | Ensuring new code matches existing codebase conventions                               | Divergence report citing peer patterns                     |
| **code-review**  | Code or diff exists and defects must be identified                                    | Verified findings across subagents                         |
| **council**      | A code change needs an independent second opinion across Copilot, Vertex, and Bedrock | Verified cross-provider agreements and disagreements       |
| **is-it-safe**   | Assessing the worst credible failure mode and blast radius before merge               | Adversarial impact report with a PROCEED/HOLD/STOP verdict |

## 🚢 Phase 5: Shipping Without the Drama

When the code is tested and clean, shipping is a deterministic, mechanical step.

- [**worktree-create**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/worktree-create/SKILL.md):
  Creates a sibling worktree (`../<repo>-<slug>/` on `<git-username>/<slug>`)
  so the main checkout stays clean on its default branch. This is now the
  default starting point for planning and execution skills when you start on
  `main` or `master`.

- [**branch**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/branch/SKILL.md):
  Cuts a feature branch in place when you want to keep working in the current
  checkout, and cleans up merged branches with `--cleanup`.

- [**commit**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/commit/SKILL.md):
  Stages and groups files sensibly, enforcing titles that explain why the change
  matters rather than listing raw mechanical steps.

- [**pr-open**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/pr-open/SKILL.md):
  Generates a ready-for-review pull request (use `--draft` for a draft) with a
  newcomer-friendly `Problem` and `Solution`, linking defined terms to
  GLOSSARY.md headings on first mention, consequence-driven titles, 1 to 3
  `Notes` bullets, and dense inventories or checklists tucked into collapsed
  `<details>` blocks via a shared PR-DESCRIPTION.md contract. For non-draft PRs,
  it hands control straight back after sharing the URL and kicks off a read-only
  background pr-monitor subagent to watch CI (including check-run annotations)
  and bots (pass `--monitor-fix-and-push` to authorise follow-up commits,
  pushes, and review updates automatically).

- [**stacked-prs**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/stacked-prs/SKILL.md):
  Coordinates dependent PR chains with the official `gh stack` CLI extension,
  opening each layer ready for review (`--auto --open`) with the same shared PR
  description rules.

- [**pr-monitor**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/pr-monitor/SKILL.md):
  Checks a PR for CI failures, check-run annotations on PR-changed files, and
  review feedback (waiting first if checks or review bots are still in flight),
  verifies every claim against the code instead of blindly obeying bots, and
  summarises the proposed fixes for approval before touching anything. Rather
  than one vague auto flag, follow-up writes are explicit: `--fix-local`
  applies verified fixes in a clean worktree at the PR head commit without
  committing or pushing, while `--fix-and-push` commits, pushes, replies,
  resolves threads, updates the amendment log, and monitors the re-run.

  Rather than force-pushing and breaking review anchors, it pushes new
  follow-up commits, replies directly inside inline threads, and marks addressed
  threads resolved. When feedback has no inline thread, it posts a fresh
  `@mention` comment so reviewers or bots actually get notified (editing a
  comment doesn't notify anyone on GitHub), while appending each round's changes
  to one consolidated amendment log comment so the PR stays easy to scan.

  Snapshots and CI/bot polling run inside a read-only
  [pr-state.mjs](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.agents/skills/pr-monitor/scripts/pr-state.mjs)
  helper (polling every 30 seconds in Node rather than burning LLM turns),
  ignoring bot "working..." placeholders and catching edited comments. After
  pushing, it watches the next CI run plus a post-CI window for slow review
  bots (2 minutes of quiet time, or up to 10 minutes while a bot is still
  pending, overridable via `--post-ci-wait`), and can spot when a bot hits an
  automatic run cap and advertises a manual trigger phrase. By default it runs
  one fix-and-monitor cycle; passing `--loop` keeps repeating up to 5 rounds
  and stops early as soon as checks are green and the PR goes quiet. Top-level
  single-pass watches run in a read-only background subagent so you get control
  back immediately (even if your local checkout moves to another branch), while
  `--loop` watches inline.

- [**pr-merge**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/pr-merge/SKILL.md)
  &
  [**worktree-cleanup**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/worktree-cleanup/SKILL.md):
  Merges an open GitHub PR after confirming checks and review status (defaulting
  to `--squash` when permitted, overridable via `--strategy`, or hands-off with
  `--auto`), then runs worktree-cleanup (or `branch --cleanup`) to remove the
  merged worktree or branch, prune remotes, and rebase the base branch.

- [**bcp**](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/bcp/SKILL.md):
  Thin coordinator that runs `branch`, `commit`, and `pr-open` (or hands off to
  `stacked-prs` when `gh stack view` finds an active stack) in one command.

## 🖥️ Running the Workspace with Herdr

All of those CLI harnesses still need somewhere sensible to live on screen.
Lately I've been using the [Herdr desktop app](https://herdr.dev/) as my
workspace (installed from my `Brewfile` and wired into `make setup_herdr`
during new-Mac bootstrap, both in my [dotfiles repo](https://github.com/Integralist/dotfiles)),
which also gives agents a clean way to drive windows without guessing tmux
incantations.

![Screenshot of my Herdr workspace](/assets/img/herdr-workspace.png)

My [herdr-control](https://github.com/Integralist/agent-skills/blob/843a97fcb2ccb23638bdb85ffa659b479235f8fa/.agents/skills/herdr-control/SKILL.md)
skill lets an agent open spaces, tabs, and splits with `herdr-app do` while
routing background commands to `hc`. To keep the skill tiny (37 lines), it
defers exact flags to `herdr-app --skill` rather than copying a manual into the
prompt, checks real pane IDs via `herdr-app ls` first, and asks before closing
anything since closing a pane kills the terminal inside it.

Running custom Pi keybindings inside another app always surfaces small
clashes, and `.config/herdr-app/keys.json` is a good example. Global
`Cmd+Shift+L` switches Herdr layouts, which would swallow pi-stash's prompt
picker. Adding `"cmd-shift-l": "terminal"` under the `"terminal"` scope in
[keys.json](https://github.com/Integralist/dotfiles/blob/e7a53d642bc3ea56e9bcda5e8afeae33df83fe8a/.config/herdr-app/keys.json)
passes the shortcut straight through to Pi whenever a terminal pane has focus.

Herdr's extension model also lets me keep daily AI spend visible without
opening another tab. A custom `main-aicosts` layout docks a fixed 32px bottom
strip running a reusable
[shell-pane](https://github.com/Integralist/dotfiles/blob/e7a53d642bc3ea56e9bcda5e8afeae33df83fe8a/.config/herdr-app/mods/shell-pane/main.js)
mod: today's model spend (`aicosts --compact`) on the left, and month-to-date
quota usage (`au --compact`, refreshed every 10 minutes) on the right.

## 🔍 Tight Feedback Loops with Crit and Hunk

One of the biggest friction points with AI workflows is the review loop.
Normally, you're either squinting at terminal diffs trying to explain in chat
which line needs changing, or you're pushing half-baked branches up to GitHub
just to use their pull request UI. Both options are clunky. Terminal diffs are
annoying to comment on with precision, and pushing to GitHub drags remote
latency and premature commits into what should be a fast local experiment.

This is where [Crit](https://github.com/tomasz-tomczyk/crit) fits in. Crit is a
lightweight, local review tool that runs in your browser. When an agent finishes
drafting a plan, generating a spec, or writing a chunk of code, I run `crit` (or
the agent triggers it via my `crit` skill). It opens an interactive review UI in
the browser where I can see the full diff, highlight specific lines, leave
inline comments, file-level notes, or general feedback, just like a GitHub PR
review, but completely local.

```bash
crit                           # branch diff against main
crit <plan-file>               # review an implementation plan or spec
crit --pr <num|url>            # fetch and review a GitHub PR locally
```

The real beauty is how it closes the loop with the agent. Crit stores review
feedback in a structured local JSON file. The agent reads that file, finds any
unresolved comments, fixes the code or plan, and replies directly to each
comment with what it changed. Once the edits are done, the agent re-runs `crit`
to trigger the next review round.

We can iterate through three or four review rounds locally in minutes, without
pushing a single commit upstream. And when everything finally looks right, `crit push` can sync those local comments straight up to the GitHub PR review if
needed. It keeps the human firmly in the driving seat without breaking the flow.

I prefer a terminal experience over a browser UI though, so nowadays I tend to
use [Hunk](https://www.hunk.dev/) instead. It gives me that same local review
loop without ever leaving my terminal window.

![Hunk](/assets/img/hunk.jpg)

To wire it into my agent workflow, I built a
[hunk](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/hunk/SKILL.md)
skill that drives a live
`hunk diff` TUI session through `hunk session` CLI commands. I keep ownership of
the interactive terminal window while the agent reloads it onto whatever I'm
reviewing: uncommitted or staged changes, a branch diff, a specific commit, or a
remote GitHub PR (for cross-repo PRs, it drops the unified diff into
`.git/hunk-review-$SESSION_ID.patch` so concurrent sessions don't clobber each
other and the working tree stays clean).

When the agent reviews a changeset, it batch-applies inline notes, scrolls the
TUI to the first stop, and highlights the exact character span I should look at.
I can step through findings by replying `next` or `prev` in chat, or press `c`
in Hunk to leave my own inline notes. Running `/hunk --comments` tells the agent
to read my threads, answer questions, and propose diffs for any requested edits
without touching repository files until I approve (passing `--address`
authorises applying them, replying, and refreshing the view). When I'm done, `/hunk --done` clears the session notes, prunes any
orphaned patch files, and restores the working-tree diff. I also set
`hideReviewedFiles = true` in my
[Hunk config](https://github.com/Integralist/dotfiles/blob/68f524be3b6d121096148e51b8c059432dc18261/.config/hunk/config.toml)
so multi-round reviews only show what still needs attention.

## 🕵️ Debugging Harnesses

When you're writing custom extensions, designing skills, or debugging an agent
that has gone off the rails, you quickly run into a brick wall: CLI harnesses
love hiding the raw HTTP traffic behind friendly spinners and formatted TUI
blocks.

If an agent ignores a prompt constraint, mangles a tool call, or blows up its
context window, you're left guessing. Did the harness inject a hidden system
prompt? Did it truncate your messages? What did the model actually stream back
before the harness parsed it?

To see what is actually happening on the wire, I built
[ai-agent-request-logger](https://github.com/integralist/ai-agent-request-logger).
It is a local Go proxy on `127.0.0.1:8787` that sits between your agent and the
model provider:

```txt
Your agent
  -> local proxy on 127.0.0.1
  -> your model provider over HTTPS
  -> the response streams back to your agent
```

Run ai-agent-request-logger, pick your agent (Claude Code, Pi, Copilot CLI,
OpenCode, Gemini CLI, or custom endpoints), and the wizard prints the launch
command or config snippet. It forwards authentication headers unchanged and
streams responses back immediately, so your normal login, usage limits, and
billing still apply.

For Claude Code, pointing traffic through the proxy is a one-liner:

```bash
ANTHROPIC_BASE_URL='http://localhost:8787' ENABLE_TOOL_SEARCH='true' claude
```

Every interaction gets saved to `.ai-agent-request-logger/logs/` (kept in
`.gitignore`) with three files:

- `.html`: a self-contained, styled browser view with system/light/dark modes,
  numbered messages, linked tool definitions, and folded prompts and responses.
  Common credential headers are masked automatically.
- `.request.txt`: the exact raw request body bytes.
- `.response.txt`: the exact raw response body bytes.

Having a clean browser view of the exact JSON payload sent and received makes
it trivial to spot prompt drift, malformed tool schemas, or unexpected harness
injections without tearing your hair out.

## 💰 Keeping Costs Sane

Running every simple command through top-tier frontier models is slow and
expensive. To keep that under control without relying on whatever a given harness
ships with, I've built a combination of custom extensions, skills, and scripts to
enforce strict financial and token discipline:

- **Model Tiering**: Subagent models are chosen by what a miss would cost.
  Mechanical work (searching files, bulk reads, formatting, drafting prose)
  runs on the cheapest tier, building from a finished task list (next-task,
  next-slice) uses a moderate tier, and judgment-heavy work (code and security
  review, root-cause diagnosis, architecture, and grilling) stays on the session
  model or better.

- **[pi-subagents](https://github.com/Integralist/pi-subagents)**: Runs
  isolated subagents in the same process. Each subagent gets its own context
  window and tool allowlist, so a deep investigation costs the main session a
  single summary line instead of ten thousand tokens.

- **[pi-context-shake](https://github.com/Integralist/pi-context-shake)**:
  Inspired by omp's `/shake`, this shakes bloated content (massive tool output,
  images, verbose thinking) out of session history in place. It atomically
  rewrites the session's `.jsonl` file and uses a context hook to keep the live
  LLM payload trimmed, saving tokens and stopping annoying compaction loops
  without losing the running session.

- **[pi-auto-model](https://github.com/Integralist/pi-auto-model)**: Routes each
  task tier to a configured model and reasoning effort, using task metadata
  where available and a classifier otherwise. Simpler tasks drop down to cheaper
  models and lower effort instead of burning frontier pricing on everything.

- **Pi transcript notices**: Enabling `cacheMisses`, `cacheWarming`,
  `compactionCosts`, and `reasoningDrops` under `notices` in
  `.pi/agent/settings.json` surfaces cache churn, compaction spend, and dropped
  reasoning inline in the transcript as they happen.

- **Multi-provider defaults**: My `agent-skills` configs also spread work across
  provider allowances, adding GitHub Copilot-backed Claude models alongside
  Bedrock in `.pi/agent/settings.json` and pinning default models for Gemini and
  Codex so sessions start on the right tier automatically.

- **[llm-stats](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/llm-stats/SKILL.md)**:
  Evaluates which models and effort tiers give the best price-to-performance
  trade-off by pulling Artificial Analysis benchmarks and plotting intelligence
  against task cost across effort levels:

  ![Artificial Analysis intelligence index vs average cost per task](/assets/img/llm-stats.png)

- **[model-stats](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/model-stats/SKILL.md)**:
  Parses local logs across every harness I use (Claude Code, Pi, Codex,
  OpenCode, Gemini CLI, Copilot CLI) and renders an interactive HTML dashboard
  showing token consumption, spending, and reasoning effort by provider, model,
  and project. When a harness doesn't log costs directly, it estimates them using
  LiteLLM pricing data:

  ![AI model usage dashboard generated by model-stats](/assets/img/model-stats.png)

- **[skill-costs.mjs](https://github.com/Integralist/agent-skills/blob/93dac4e9ea6211ef1b7d5f809450866314687b9e/.claude/scripts/skill-costs.mjs)**:
  Hooks into Claude Code's session-end logger to record per-skill invocation
  counts and cost deltas in `~/.claude/skill-costs.jsonl`, making it easy to
  see which skills actually earn their keep and which model-invocable skills sit
  unused.

- [**caveman**](https://github.com/Integralist/agent-skills/blob/6c2e03762eb5b759406b6e19f9cb0f188ee33852/archive/skills/caveman/SKILL.md) (archived):
  An ultra-compressed communication mode (~75% token reduction) for rapid
  back-and-forth debugging when full conversational prose just gets in the way.

I also track daily spend directly in my terminal with an [`aicosts`](https://github.com/Integralist/dotfiles/blob/e7a53d642bc3ea56e9bcda5e8afeae33df83fe8a/.config/zsh/functions.zsh#L645-L866) script I wrote, giving me a quick breakdown of where tokens (and dollars) are actually going across models and harnesses:

![AI model costs breakdown in the terminal](/assets/img/ai-costs.png)

While `aicosts` is great for spotting model-level daily trends, I also wanted a
single command for the bird's-eye view: month-to-date spend across all my
harnesses, set against their respective company allowances. For that, I wrote
the [`au`](https://github.com/Integralist/dotfiles/blob/e7a53d642bc3ea56e9bcda5e8afeae33df83fe8a/.config/zsh/functions.zsh#L917-L1253)
function in my dotfiles (short for "AI usage"):

![Month-to-date AI usage and quota breakdown in the terminal](/assets/img/ai-usage.png)

`au` combines usage and quota reports from my harnesses and providers. It
reconciles overlapping totals against their allowances and highlights today's
spend in one dashboard (retrying transient `claude-usage` timeouts automatically).
Both `aicosts` and `au` now stage only recent Gemini session logs into a
temporary `GEMINI_DATA_DIR` instead of rescanning old history (cutting runs from
nearly two minutes down to about 8 seconds), strip long Bedrock ARN prefixes,
honour `CLICOLOR_FORCE`, and offer a `--compact` flag for that single-line
Herdr status strip.

## 🏢 Team Adoption: When Others Vendor Your Workflows

It's one thing building a workflow for yourself where you tolerate your own
quirks. It's quite another when colleagues look at the strategic and tactical
planning processes you've put together and decide they want them baked directly
into their own team repositories.

At my current employer, that is exactly what has happened. Multiple teams
actually vendor my skills directly into their projects. They aren't just copying
a few ad-hoc prompt snippets into a scratchpad, either. They treat the skills
like an audited third-party dependency using a dedicated vendoring script
(`bin/agent-skills.sh`), an allowlist, and a lockfile.

### The allowlist: .agents/skills.allowlist

The allowlist explicitly specifies which skills get vendored into the project's
`.agents/skills/` directory (the `shared/` directory is always included
automatically). It lists the primary workflows the team relies on, along with
any prerequisite dependencies they call into:

```txt
# Skills vendored from Integralist/agent-skills by bin/agent-skills.sh;
# shared/ is always vendored.
# Top-level skills, sorted alphabetically.
agents-md
architect
code-module-design
conventions-acceptance-tests
conventions-go
conventions-markdown
conventions-mermaid
conventions-python
is-it-safe
next-slice
next-task
pdd
spec-delta
to-adr
to-plan
to-prd
to-spec
to-tasks
voice-product
writing-for-agents

# Required by next-slice and next-task.
code-review
# Required by next-slice and next-task when the user chooses to commit.
commit
# Required by commit when declining to commit on main or master.
branch
# Required by architect; research when scope is unclear.
clarify
# Required by architect and pdd.
critique
# Required by architect.
research
# Required by architect and pdd.
grill-with-docs
# Required by grill-with-docs.
domain-modeling
# Required by grill-with-docs.
grilling
# Required by conventions-acceptance-tests, conventions-go, and to-tasks.
go-testing
```

What started out as teams borrowing a few tactical execution skills (to-spec,
to-plan, to-tasks) has quickly expanded. Recently, teams have been updating
their allowlists to pull in the entire strategic planning machinery:
[architect](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/architect/SKILL.md)
and the whole constellation of skills it coordinates across (clarify,
research, grill-with-docs, domain-modeling, to-adr, to-prd, and
code-module-design).

### The lockfile: .agents/skills.lock

To prevent silent drift or accidental local edits, the vendoring script writes a
lockfile pinning the exact commit and a sha256 tree hash:

```ini
repository=https://github.com/Integralist/agent-skills.git
ref=main
commit=337e8299cfd8b85348292e88a8b0f449abdaf310
tree=c4a40aac85d8f11b00661dc3fb777fcd76516f1f24615767eecf1578efc35925
subdirectories=.agents/skills
allowlist=.agents/skills.allowlist
```

The script supports three modes:

- **update**: fetches the allowlisted skills from upstream, writes the byte-for-byte
  content to `.agents/skills/`, and regenerates the lockfile with the new commit
  and tree hash.
- **check**: clones the upstream remote and reports whether the pinned ref has
  moved.
- **verify**: an entirely offline check that calculates the sha256 tree hash of
  the local `.agents/skills/` directory and asserts that it matches `tree` in the
  lockfile.

That `verify` command runs inside local lint loops (`bin/lint.sh`) and CI
pipelines. If someone tries to manually tweak a vendored skill inside the repo,
or if files get out of sync with the lockfile, the build immediately fails
offline. Upgrades only happen deliberately via pull requests that update the
pin.

Having teams vendor your workflow like a third-party software dependency is
enormously flattering, but it also validates the time spent designing these
pipelines. Instead of every team reinventing how to interview a problem, write a
functional spec, or break milestones into TDD tasks, they get a repeatable,
battle-tested planning framework right inside their repo.

## 🧑‍🏫 Teaching with Slides

Engineering isn't just churning out code. A good chunk of the job is explaining
complex systems to peers, onboarding team members, or helping someone grasp an
unfamiliar concept without overwhelming them.

That is where [teach-with-slides](https://github.com/Integralist/agent-skills/blob/main/.agents/skills/teach-with-slides/SKILL.md)
comes in. Instead of spitting out a dry wall of text or generic bullet points,
it builds a structured, beginner-friendly learning deck. It establishes a
proper learning arc, starting with a relatable hook, introducing the core
mental model, and breaking the topic down into digestible steps.

It also handles the presentation format depending on what I need: HTML for a
quick browser deck, PPTX or Google Slides when it needs editing, or PDF for
sharing. It keeps slides focused on a single idea, leans heavily on Mermaid
diagrams to show relationships rather than describing them, and applies clean
visual themes (a warm Claude-inspired palette or an informal Fastly-inspired
style for colleagues).

![Teach with Slides](/assets/img/teach-with-slides.png)

## 💬 Prepping Retros and 1:1s

Another awkward part of engineering is preparing for team retrospectives and
one-to-ones. Most of us rely on whatever annoyed us over the last forty-eight
hours, meaning chronic friction gets forgotten while yesterday's hiccup takes
centre stage. The real trail is in Slack, scattered across team channels and
DMs.

That is where [talking-points](https://github.com/Integralist/agent-skills/blob/328bc82b4874e50c2c1bbc3b8b25ee50e595fa3d/.agents/skills/talking-points/SKILL.md)
comes in. It uses a Slack MCP connector to search messages, team channels, and
DMs across a configurable lookback window. Rather than dumping raw hits, it
groups messages by topic and ranks them by frequency, breadth across teammates,
recency, and emotional intensity.

Crucially, it tags the audience for each item (retro for public channel topics,
1:1 for private DMs or personal behaviour). It
prints a ranked terminal summary with the signal and a concrete proposal to
bring, while keeping everything local: basic config on disk, messages in chat,
DMs paraphrased, and credentials redacted on the fly.

## 🎬 Examples in Action

### 🚀 The BCP Workflow

The bcp skill ties together the final shipping loop: "Branch, Commit, Pull
Request".

The recording looks slower than it needs to because I was lazy about switching
from my usual setup, which is overkill for mechanical Git work. A lighter model
would make it quicker and cheaper.

You might also wonder whether having an agent create branches, commit code, and
open PRs is complete overkill. Personally, I don't think so. Crafting
descriptive branch names, staging logical commits with useful context, and
writing PR descriptions that clearly outline the problem, solution, and
supporting diagrams takes genuine effort and mental bandwidth. Offloading that
ceremony lets me stay focused on the actual problem without cutting corners on
repository hygiene.

<script src="https://asciinema.org/a/Sn4shgXE3mYhLdgW.js" id="asciicast-Sn4shgXE3mYhLdgW" async="true"></script>

## 🏁 Wrapping Up

I don't think coding agents are going to replace engineers anytime soon.
Equally, writing them off as useless gimmicks misses how much time they can save
when you treat them properly.

If you let an agent write code without tests or boundaries, you'll end up with
unmaintainable junk. Wrap them in a sensible pipeline, make TDD non-negotiable,
and demand proof for every claim, and they become genuinely useful.

If you want to borrow any of the skills or conventions, have a browse around the
[agent-skills] repo and tweak them to suit your own workflow.

[agent-skills]: https://github.com/Integralist/agent-skills
