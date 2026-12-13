# Arcane Skills

To use these skills add them via the skills.sh cli tool:

`npx skills add getarcaneapp/skills@arcane-cli -g`

## Plugin marketplaces

The Arcane plugin packages the existing `arcane-cli` skill. It does not install
the CLI, create credentials, or add an MCP server. Install `arcane-cli`
and configure your Arcane server as described in the [skill](arcane-cli/SKILL.md).

### Codex

```sh
codex plugin marketplace add getarcaneapp/skills
codex plugin add arcane@arcane-skills
```

### Claude Code

Run these commands in Claude Code:

```text
/plugin marketplace add getarcaneapp/skills
/plugin install arcane@arcane-skills
```
