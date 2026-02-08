# Agent Skills Best Practices

Expert guidance for creating, scaffolding, and reviewing high-quality Agent Skills — aligned to official best practices from leading coding agent platforms.

## What This Skill Does

When installed, this skill teaches your coding agent **how to build great skills**. It provides:

- **YAML Frontmatter** — correct formatting, required fields, naming rules
- **Progressive Disclosure** — keep SKILL.md concise by layering content into `references/` files
- **Source Fidelity** — never fabricate content beyond what the source material provides
- **MCP Integration** — tool naming, dependency declaration, error handling
- **Testing & Distribution** — triggering tests, functional tests, publishing checklist

## When It Activates

This skill is triggered when you:

- Ask to **create a new skill** or **generate a SKILL.md**
- Ask to **scaffold**, **review**, or **improve** an existing skill
- Ask about **skill structure**, **frontmatter**, or **triggers**
- Ask about **skill testing** or **distribution**
- Mention **SKILL.md**, **agent skill**, or **skill best practices**

## Installation

### Claude Code (CLI)

```bash
claude skill add --from https://github.com/featbit/skills-build-best-practice
```

### Manual Installation

1. Clone or download this repository
2. Copy the `skills/agent-skills-best-practices/` folder into your project's `skills/` directory
3. The skill will be automatically detected on next agent session

## Skill Structure

```
.claude-plugin/
  plugin.json                      # Plugin metadata for marketplace distribution
skills/
  agent-skills-best-practices/
    SKILL.md                         # Core instructions (~450 lines)
    references/
      progressive-disclosure.md      # Patterns, rules, anti-patterns
      real-world-examples.md         # Complete working skill examples
      workflows-and-feedback.md      # Workflows, checklists, validation
      mcp-integration.md             # MCP tool naming & error handling
      plugin-distribution.md         # Plugin packaging & marketplace publishing
      troubleshooting.md             # Common failure modes & fixes
```

## Key Principles

### 1. Concise ≠ Delete

"Keep SKILL.md concise" means **reorganize into layers**, not remove content. Move detailed docs to `references/` and link to them.

### 2. Source Fidelity

When generating a skill from existing material (README, SDK docs), the agent will **only include information that exists in the source**. No fabricated examples, no hallucinated platform support. Gaps are left as TODOs until you explicitly ask to fill them.

### 3. Progressive Disclosure

Content is organized in three levels:

| Level | Where | When Loaded |
|-------|-------|-------------|
| 1 | YAML frontmatter | Always (system prompt) |
| 2 | SKILL.md body | When skill is relevant |
| 3 | `references/` files | When specific detail is needed |

### 4. Set the Right Degree of Freedom

- **High freedom** — heuristics and goals for flexible tasks
- **Medium freedom** — templates when a preferred pattern exists
- **Low freedom** — exact scripts for high-stakes operations

## Plugin Distribution

This repository includes a `.claude-plugin/marketplace.json` file that enables easy installation via Claude Code and other skill-compatible coding agents:

```bash
claude skill add --from https://github.com/featbit/skills-build-best-practice
```

The marketplace metadata includes:
- **Repository and owner info** — Publisher identification
- **Plugin entries** — Individual skills with their metadata
- **Name, version, and description** — For each skill
- **Author and repository** — Attribution and source
- **Keywords and category** — Marketplace discoverability
- **License** — Usage terms

The `marketplace.json` format supports multiple skills per repository and provides better organization than the legacy `plugin.json` format.

When creating your own skills, the skill teaches how to create this marketplace structure for distribution. See the "Plugin Distribution & Marketplace" section in the skill or [plugin-distribution.md](skills/agent-skills-best-practices/references/plugin-distribution.md) for complete guidance.

## Example Usage

After installing this skill, ask your coding agent:

```
Create a skill from this README: https://github.com/example/my-sdk
```

```
Review my current SKILL.md and suggest improvements
```

```
Help me restructure this 800-line skill using progressive disclosure
```

The agent will follow the best practices defined in this skill — including **not making up content** that isn't in your source material.

## License

MIT — see [LICENSE](LICENSE) for details.

## Resources

- [Skills Overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Skills Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [MCP Docs](https://modelcontextprotocol.io)
