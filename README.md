<p align="center">
  <img src="./assets/aku-aku.webp" alt="Aku Aku mask" width="240">
</p>

# aku aku

ai agent taste, version-controlled.

instructions, skills, configs, workflows, and the occasional strong opinion. part backup, part public goods.

named after **Aku Aku**, the protective mask power-up from *Crash Bandicoot*.

fork what hits. remix to taste. leave the rest.

## plug it in

clone the repo, `cd` into it, then make [`AGENTS.md`](./AGENTS.md) the source of truth:

```sh
mkdir -p "$HOME/.claude" "$HOME/.codex" "$HOME/.config/opencode"
ln -sfn "$PWD/AGENTS.md" "$HOME/.claude/CLAUDE.md"
ln -sfn "$PWD/AGENTS.md" "$HOME/.codex/AGENTS.md"
ln -sfn "$PWD/AGENTS.md" "$HOME/.config/opencode/AGENTS.md"
```

one file, same taste everywhere. the `-f` replaces anything already living at those paths, so back it up first if needed.

claude code reads `~/.claude/CLAUDE.md`; [codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) reads `~/.codex/AGENTS.md`; [opencode](https://opencode.ai/v2/docs/instructions) reads `~/.config/opencode/AGENTS.md` and does not fall back to `CLAUDE.md`. all three resolve to the file tracked here.

git can preserve symlinks inside a repo, but it cannot install them elsewhere in your home directory. these few commands are the tiny installer.

## bootstrap testing

starting a new project, or working in one with no tests yet? point your agent at
[`testing-setup.md`](./testing-setup.md) and ask it to build the test environment
around those preferences.

for example:

```text
set up testing for this project following /path/to/aku-aku/testing-setup.md.
adapt the guide to the project's stack and existing conventions.
```

this is an optional playbook, not a global instruction. it is intentionally not
referenced from `AGENTS.md`, so it only applies when you explicitly hand it to an
agent.

## notifications and PR reviews

[`notification-review-workflow.md`](./notification-review-workflow.md) covers inbox
cleanup, grouping pending work by task, risk checks, paranoid-bunch reviews, and
human review requests. Hand it to an agent when sorting GitHub notifications or
reviewing a batch of PRs.

## recommended skills and plugins

[`recommended-skills-and-plugins.md`](./recommended-skills-and-plugins.md) is the
shortlist of skills and plugins used most often here, what each one is for, and which
ones combine well.

it is a recommendation catalog, not an installer or a global instruction. point an
agent at it when choosing capabilities for a project or task; nothing in `AGENTS.md`
loads the list automatically.

## skills

[`skills/`](./skills) holds skills this repo ships. install them with:

```sh
npx skills add sorodrigo/aku-aku
```

the installer writes the skills to `~/.agents/skills`. [opencode](https://opencode.ai/v2/docs/skills) reads that directory directly, so the same install covers it with no extra step.

- [`paranoid-bunch`](./skills/paranoid-bunch/SKILL.md) — review code, a change, a plan, or a spec for needless complexity, then decide on each issue.
- [`tau`](./skills/tau/SKILL.md) — recall past work and save decisions across sessions. see [Upbeat’s skills repo](https://github.com/upbeat-works/skills) for [Tau setup and install steps](https://github.com/upbeat-works/skills#tau).
- [`pr-inbox`](./skills/pr-inbox/SKILL.md) — clean notifications and group unread plus pending PRs.
- [`pr-triage`](./skills/pr-triage/SKILL.md) — add change labels and initial risk.
- [`pr-task-review`](./skills/pr-task-review/SKILL.md) — review related PRs, share authorized findings and flag human decisions.
- [`design-roast`](./skills/design-roast/SKILL.md) — critique UI against user needs and app design, with images for useful improvements.
- [`pr-walkthrough`](./skills/pr-walkthrough/SKILL.md) — explain flagged work and discuss one decision at a time.
- [`pr-review-flow`](./skills/pr-review-flow/SKILL.md) — connect the four stages and resume from current progress.

Install the five PR skills together with `paranoid-bunch` and `design-roast`; they share tracker rules
in `pr-review-flow`. Design roast uses the `frontend-design` plugin and image generation.

## subagents

[`senior-code-reviewer`](./subagents/senior-code-reviewer.md) reviews code, design
choices, and tests. [Setup steps](./subagents.md) cover Claude Code, OpenCode, and
Codex's `/import` command.

## License

Original material in this repository is available under the [MIT License](./LICENSE). The Aku Aku character and artwork belong to their respective rights holders and are not covered by that license. [Image source](https://crash-bandicoot.fandom.com/fr/wiki/Aku_Aku).
