# analyse-pr

An agent skill that explains a pull request to an engineer who is new to the repository. It teaches instead of reviewing: domain concepts first, then the generic problem, why this repo needed the change, and a before/after walkthrough. It gives no verdict, changes no code, and posts nothing to the PR.

## Install

Pick **one** method per agent. Installing both gives you the skill twice.

### Claude Code (plugin)

```
/plugin marketplace add 21Rachit/analyse-pr-skill
/plugin install analyse-pr@analyse-pr-marketplace
```

Plugin updates: `/plugin marketplace update analyse-pr-marketplace`.

### Any agent (skills CLI)

```
npx skills@latest add 21Rachit/analyse-pr-skill -a claude-code
```

Omit `-a` to choose the agent interactively. This copies `SKILL.md` into your project so you can edit it.

### Manual

Copy `skills/analyse-pr/` into `~/.claude/skills/` (all projects) or `<repo>/.claude/skills/` (one project).

## Usage

In a repo, on a branch with an open PR:

```
/analyse-pr
```

Or ask: "explain this PR", "walk me through this diff", "what does this branch change?". With no argument it uses the PR for the current branch. It needs the `gh` CLI for PR lookup, or you can point it at a diff.

## Repo layout

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   makes this repo installable as a marketplace
skills/analyse-pr/SKILL.md        the skill
examples/PR-7459-explained.md     sample output for a real public PR
```

## License

MIT
