# pstack portable skills

Harness-agnostic ports of the skills from **pstack**, a Cursor plugin by
Lauren Tan ("poteto").

- Original plugin: https://github.com/cursor/plugins/tree/main/pstack
- Author: Lauren Tan
- Source version ported: pstack 0.15.43 (upstream commit `e559e62`)
- License: MIT (original `LICENSE` reproduced in this repo)

This is not the full pstack plugin. It holds every pstack skill that works
without Cursor infrastructure, in the standard `SKILL.md` format, so you can
drop it into any agent's skills directory, whatever coding agent or IDE you
use. Where a skill used a Cursor-only mechanism for one step, only that step
was changed. The lists below name each change.

Every ported `SKILL.md` adds one frontmatter line, `license: MIT`. Skill text
does not mention pstack or Cursor. That provenance lives in this README.

## What was excluded, and why

- `setup-pstack`: writes a Cursor Rules file
  (`~/.cursor/rules/pstack-models.mdc`) that maps each role to a model.
  Here, the user names models in the request, or the skills use the
  defaults in poteto-mode's Subagents section, so there is nothing to set up.
- `poteto-help`: a help desk for installing and using pstack in Cursor
  (Custom Modes, the playbooks, the pstack guide, links into the plugin).
  This README does that job here.
- `make-bot-ui`: built on Cursor Automations. It creates a webhook routine
  with `update_state`, posts to `api2.cursor.sh`, and asks for the key with
  a `SendToUser` secret request. None of these exist outside Cursor.
- Five of poteto-mode's 22 playbooks, plus its
  `references/bugbot-triage.md` and `scripts/` (PR watcher, worktree audit):
  - Babysit, Shipping, and Autopilot-full run on Bugbot, Cursor cloud
    agents, `cursor-team-kit`, and the PR-watcher script.
  - Autopilot-stack only amends Autopilot-full, so it cannot stand alone.
  - Worktree cleanup relies on the worktree-audit script and Cursor's chat
    sidebar.
- `agents/poteto-agent.md`: a Cursor plugin subagent persona that pins a
  Cursor model slug and finds poteto-mode under `~/.cursor/plugins/`.
  poteto-mode's `worker.md` and Subagents section replace it.
- `automations/benny`: runs only on Cursor Automations.
- `docs/guide` and `docs/harness`: pstack's own user guide and its Claude
  Code plugin adapter. They are documentation, not skills, although the
  adapter's mappings guided several of the edits below.

## What was ported unchanged

Copied verbatim from pstack 0.15.43, including reference files and scripts,
plus the `license: MIT` line.

Principles (engineering judgment, one rule per skill):

- `principle-attack-the-premise`
- `principle-boundary-discipline`
- `principle-build-the-lever`
- `principle-encode-lessons-in-structure`
- `principle-exhaust-the-design-space`
- `principle-experience-first`
- `principle-explain-the-number`
- `principle-fix-root-causes`
- `principle-foundational-thinking`
- `principle-guard-the-context-window`
- `principle-laziness-protocol`
- `principle-make-operations-idempotent`
- `principle-migrate-callers-then-delete-legacy-apis`
- `principle-minimize-reader-load`
- `principle-model-the-domain`
- `principle-never-block-on-the-human`
- `principle-outcome-oriented-execution`
- `principle-prove-it-works`
- `principle-redesign-from-first-principles`
- `principle-separate-before-serializing-shared-state`
- `principle-sequence-verifiable-units`
- `principle-subtract-before-you-add`
- `principle-test-behavior-not-implementation`
- `principle-type-system-discipline`

Code, writing, and workflow:

- `typescript-best-practices`, `tdd`, `unslop`, `technical-writing`
- `blast-radius`, `teach`, `why`, `architect`, `correct`
- `sharpen`, `in-your-own-words`, `bro`, `ketchup-video`
- `benchmark-checklist`, `figure-it-out`
- `maintain-formal-verification-skill`

Upstream marked `unslop` and `typescript-best-practices`
`disable-model-invocation: true` after 0.14.2. In this repo they could
always load on their own, and people install them one skill at a time,
without poteto-mode to route to them. So those two leave that line out and
stay model-invocable. Every other skill keeps
upstream's frontmatter.

## What was ported with a precise edit

Each skill below needed a Cursor-only mechanism replaced, or pointed at a
file this repo does not ship. The rest of its text is upstream's.

Subagents and models:

- `no-comments`: upstream spawns the plugin-registered `comment-sicko`
  subagent type. Here it spawns a fresh, isolated subagent with
  `references/comment-sicko.md` (the persona's upstream text, verbatim) as
  its instructions. Without subagents, the agent adopts the persona for an
  isolated review pass.
- `how`: upstream spawns a Cursor `Task` with `subagent_type:
  generalPurpose` and `readonly: true`. Here it spawns one read-only
  subagent. In Claude Code that is an `Explore` agent, which keeps shell
  access, so the brief says not to edit. Without subagents, the agent
  explores inline.
- `arena`, `interrogate`, `swarm`: upstream reads each role's model from the
  Cursor model rule. Here the user's named models win, and the fallbacks
  are upstream's own defaults: Fable 5.2, Opus 5.5, and another vendor such
  as Gemini 4 Carbon for panels, and Opus 5.5 at high for swarm workers. The
  text says how to set `model` and `effort` on Claude Code's `Agent` tool,
  and what to do when another vendor's model cannot run, as in Claude Code.
  `swarm` gives each worker a git worktree (Claude Code: `isolation:
  "worktree"`) instead of a Cursor cloud agent. `interrogate` spawns
  general-purpose adversaries, each in its own worktree.
- `show-me-your-work`: upstream audits the log against Cursor's
  `agent-transcripts/` folder. Here it reads the run's own transcript, if
  the environment keeps one. The cross-vendor review step also says what to
  do when only one vendor's models are available.

Paths and tools:

- `create-verification-skill`, `maintain-verification-skill`: the generated
  skill went to `.cursor/skills/verify-<app>/`. Here it goes to the
  project-level skills directory the agent reads (Claude Code:
  `.claude/skills/`), or to the repo's existing one. The maintenance pass's
  read-only source wave also covers read-only subagents that can still run
  commands, and environments without subagents. The earlier port excluded
  both skills as part of a "multi-model panel". They are not one, and they
  need no Cursor infrastructure.
- `create-formal-verification-skill`: drops the word "pstack" from its
  `/statechart` reference.
- `recall`: upstream reads transcripts from
  `~/.cursor/projects/<slug>/agent-transcripts/`. Here they come from
  wherever the harness keeps this workspace's session logs, with Claude
  Code's layout spelled out (`~/.claude/projects/<slug>/<session>.jsonl`).
  Without readable transcripts, the skill uses the shared record and live
  state alone. Cursor's "agent mode" note was reworded. Its pointer to the
  `session-pickup` playbook is upstream's, because that playbook is now
  ported.
- `reflect`: copies skills to the project or user skills directory the agent
  reads instead of `.cursor/skills/`.
- `automate-me`: Cursor's built-in `create-skill` becomes any
  skill-authoring guide (such as Anthropic's `skill-creator`), with the
  Agent Skills format as the fallback. `AskQuestion` becomes a structured
  question tool where one exists (`AskUserQuestion` in Claude Code), and
  plain text otherwise. `.cursor/skills` paths become `<skills-dir>`.
- `ketchup`: `/visualize` is a Cursor built-in. Here it is "a charting or
  diagram tool your environment offers".
- `statechart`: the private npm package is renamed from
  `@cursor-skill/statechart` to `statechart-skill`. Nothing imports it by
  name. The test corpus's recorded TLC output still shows upstream's build
  paths, because it is fixture data.

## What was recreated, not ported

- `poteto-mode`: upstream's routing hub dispatches to 22 playbooks, a
  Cursor plugin persona (`poteto-agent`), skills from another Cursor plugin
  (`deslop`, `control-ui`, `control-cli`), and the Cursor model rule. So
  `skills/poteto-mode/SKILL.md` is a rewrite. The Principles index,
  Autonomy, Writing the reply, and parts of the Subagents section are
  upstream's text verbatim. `worker.md`, the operator's rules that every
  spawned agent reads first, is copied verbatim. The trigger list routes
  only to skills in this repo. The Subagents section keeps upstream's
  per-role model defaults and level rules, and says how to apply them in
  Claude Code.

  The Playbooks section is upstream's, listing the 17 playbooks ported to
  `skills/poteto-mode/playbooks/`: Investigation, Bug fix, Perf issue,
  Hillclimb, Runtime forensics, Trace forensics, Feature, Refactoring,
  Prototype, Visual parity, Authoring a skill, Eval, Autonomous run,
  Session pickup, Pause safely, Multi-phase plan, and Opening a PR. They
  are upstream's text with these edits:
  - "The (matching) control skill" (`control-ui` and `control-cli` from
    `cursor-team-kit`) becomes the project's verification skill.
    Prototype also allows a browser driver, and Runtime forensics a
    profiler.
  - "Your configured *role* model (default `claude-opus-5-5-xhigh-fast`)"
    becomes the code model from the Subagents section.
  - Cursor's `/loop` becomes the harness's loop or scheduled-wake command
    (`/loop` in Claude Code). Autonomous run says what to do without one,
    and its `AskQuestion` ban becomes a ban on any tool that puts a
    question to the human.
  - Opening a PR: `/deslop` from `cursor-team-kit` becomes a plain cleanup
    step, the PR tool loses Cursor's `draft: false` field, and the babysit
    note is dropped. Investigation drops its "no babysit".
  - Authoring a skill: Cursor's built-in `create-skill` becomes the agent's
    skill-authoring skill (such as Anthropic's `skill-creator`), with the
    Agent Skills format as the fallback.
  - Eval and Session pickup: Cursor's `agent-transcripts/` path becomes
    wherever the harness keeps transcripts, pointing to `recall` for
    Claude Code's layout. Eval grades from code shape alone, and says so,
    when it can read no transcripts. Eval's `claude-opus-5-5-medium-fast`
    dispatcher becomes Opus 5.5 at medium.

## Using these skills

### Install with the skills CLI

This repo's layout (`skills/<name>/SKILL.md`) matches what the open-source
[`skills` CLI](https://github.com/vercel-labs/skills) expects, so any skill
here installs with one command, no cloning required:

```bash
# List every skill in this repo
npx skills add pasevin/pstack-portable-skills --list

# Install one skill into the current project
npx skills add pasevin/pstack-portable-skills --skill unslop

# Install a skill for every project on your machine
npx skills add pasevin/pstack-portable-skills --skill unslop -g

# Install everything in this repo
npx skills add pasevin/pstack-portable-skills --all
```

The CLI supports 75+ agents (Claude Code, Cursor, Codex, and more) via the
`--agent` flag; see its README for the full list.

### Install by hand

Copy any `skills/<name>` directory into wherever your agent or tool reads
skills from (for example a `skills/` directory read by your coding agent,
whether that's a user-level directory or a project-level one). Each skill is
self-contained in its own directory with a `SKILL.md` and, where noted above,
a `references/` or `scripts/` subdirectory.

### Cross-references and requirements

Skills name each other in prose. For example, `blast-radius` hands wide
changes to `arena`, `teach` runs `how` and `why`, and many skills read the
Subagents section of `poteto-mode` to pick a subagent's model and reasoning
level. Every skill they name is in this repo, so installing everything with
`--all` keeps each cross-reference working. A skill still works alone. It
just cannot hand that step off.

Most skills invoke with a slash command or by name, because their
frontmatter sets `disable-model-invocation: true`. `unslop` and
`typescript-best-practices` also load on their own.

Some skills need tools on the machine:

- `statechart` runs a TypeScript CLI on Node 22.18+ (22.x), Node 23.6+,
  Bun 1.1.5+, or Deno 2+. Its first run installs TLC and Java with `mise`
  and needs the network. Rendering an SVG uses the `pele` npm package.
- `ketchup-video` renders a short video, so it needs a renderer such as
  `ffmpeg`.
- `arena`, `interrogate`, `swarm`, and the cross-vendor step of
  `show-me-your-work` work best where the agent can run subagents on more
  than one model. Each says what to do when it cannot.

## Changelog

### 0.15.43 playbooks, part 2

- Ported the Authoring a skill, Eval, and Session pickup playbooks. Each
  had one Cursor-only step (see "What was recreated, not ported").
  poteto-mode now lists 17 playbooks.
- `recall` gets back upstream's pointer to the Session pickup playbook.
- Upstream is still at 0.15.43, with no pstack changes since `e559e62`.

### 0.15.43 playbooks

- Ported 14 of poteto-mode's 22 playbooks with precise edits (see "What
  was recreated, not ported"). This covers the eleven named last time
  with no Cursor-specific terms, plus Opening a PR, Bug fix, and
  Autonomous run, which they hand off to. Autopilot-stack, listed last
  time, turned out to be only an amendment to the Cursor-bound
  Autopilot-full, so it stays out.
- poteto-mode gains upstream's Playbooks section and routes forks to the
  Prototype playbook again.
- `benchmark-checklist` and `figure-it-out` return to upstream's exact
  text, because the playbooks they name now exist.

### 0.15.43 sync

- Source moved from pstack 0.14.2 to 0.15.43.
- Synced every previously ported skill to its 0.15.43 text and reapplied
  the portable edits.
- Added the skills upstream introduced since 0.14.2 that work outside
  Cursor: three principles (`attack-the-premise`, `explain-the-number`,
  `test-behavior-not-implementation`), `benchmark-checklist`, `correct`,
  `sharpen`, `in-your-own-words`, `ketchup`, `ketchup-video`, `statechart`,
  and the formal verification pair.
- Ported skills the earlier port had excluded, now that each Cursor-only
  step has a portable replacement: `create-verification-skill`,
  `maintain-verification-skill`, `how`, `why`, `architect`, `arena`,
  `interrogate`, `swarm`, `figure-it-out`, `recall`, `reflect`, and
  `automate-me`. Also added `bro` and `technical-writing`, which
  pstack 0.14.2 shipped but the earlier README never listed.
- Rebuilt the `poteto-mode` recreation around the new skills, with
  upstream's `worker.md` and a portable Subagents section.
- Still excluded: `setup-pstack`, `poteto-help`, `make-bot-ui`, the
  poteto-mode playbooks, `poteto-agent`, and the benny automation.

### 0.14.2 port

- First port: 21 principles, `typescript-best-practices`, `tdd`, `unslop`,
  `blast-radius`, `teach`, and `no-comments` and `show-me-your-work` with
  precise edits, plus a `poteto-mode` recreation.
