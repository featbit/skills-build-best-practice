---
name: agent-skills-best-practices
description: Expert guidance for creating, scaffolding, and reviewing Agent Skills (SKILL.md). Use when the user wants to create a new skill, generate a SKILL.md file, improve an existing skill, or asks about skill structure, frontmatter, triggers, testing, or distribution. Covers YAML formatting, progressive disclosure, MCP integration, reference file organization, and troubleshooting.
license: MIT
metadata:
  author: FeatBit
  version: 1.0.0
  category: skill-development
---

# Claude Skills Best Practices

Expert guidance for creating production-ready Claude skills, aligned to the official Best Practices. Additional details from prior guides appear only as supplements.

## ⚠️ Critical Understanding: "Concise" ≠ "Delete"

When this skill says "keep SKILL.md concise", it means:
- ✅ **Reorganize** content into a layered structure (Progressive Disclosure)
- ✅ **Move** detailed content to `references/` files
- ✅ **Preserve** all important information
- ❌ **NOT delete** important documentation

**If you're restructuring a skill**: Create `references/` directory and move detailed content there. The total amount of content stays the same—it's just better organized.

## ⚠️ Source Fidelity: Do NOT Fabricate Content

When generating a skill FROM existing source material (README, SDK docs, API reference, etc.):

- ✅ **ONLY** include information that **exists in the source material**
- ✅ If the source is missing examples, platform configs, or edge cases — **leave them out** or mark as `<!-- TODO: add when available -->`
- ✅ It is OK for the generated skill to have **gaps** — an incomplete but accurate skill is far better than a complete but hallucinated one
- ❌ **NEVER** fabricate examples, code snippets, configuration details, platform support, or API behavior that is not in the source
- ❌ **NEVER** infer "likely" features or parameters that the source does not explicitly mention

**Only supplement content beyond the source when the user explicitly requests it.** If the user says "add examples" or "fill in the missing platforms", then generate — otherwise, stay faithful to the source.

## When to Use This Skill

Activate this skill when:
- Building a new skill from scratch
- Reviewing or improving existing skills
- Debugging skill triggering issues
- Integrating skills with MCP servers
- Planning skill architecture and structure
- Troubleshooting skill upload or execution problems

## Core Principles (Best Practices)

### Concise Is Key

⚠️ **IMPORTANT**: "Concise" means well-organized, NOT incomplete. Read "Progressive Disclosure" below to understand how to keep content short WITHOUT losing information.

Your Skill shares a limited context window with system prompts, conversation history, and other Skills. Keep SKILL.md short and focused.

**Assume Claude is already smart** — only add information Claude wouldn't know, or project-specific rules it must follow.

**How to achieve conciseness**: Use Progressive Disclosure (see below) to move detailed content to reference files.

### Set the Right Degree of Freedom

Match instruction specificity to task risk:

- **High freedom** (heuristics and goals) for flexible tasks.
- **Medium freedom** (templates or pseudocode) when a preferred pattern exists.
- **Low freedom** (exact scripts/commands) for fragile or high-stakes operations.

### Test Across Models

Skills are model-sensitive. Verify your Skill works with all models you intend to use and adjust detail level as needed.

### Progressive Disclosure (Three-Level System)

**This is HOW you achieve "concise" without losing information.**

Progressive Disclosure means **reorganizing content, NOT deleting it**. Think of it as a table of contents system:

**Keep ALL important information, but organize it in layers.**

Progressive Disclosure means **reorganizing content, NOT deleting it**. Think of it as a table of contents system:

**Level 1: YAML Frontmatter**
- Always loaded in system prompt
- Minimal activation signals only
- What: Just the trigger words

**Level 2: SKILL.md Body**
- Loaded only when the Skill is relevant
- Primary instructions and **navigation to detailed docs**
- What: Overview + links to Level 3

**Level 3: Linked Files (references/)**
- Loaded only when Claude needs that specific detail
- Complete documentation, examples, scripts
- What: **ALL the detailed content you want to preserve**

**❌ Anti-pattern**: Deleting important information to make SKILL.md shorter  
**✅ Correct pattern**: Moving detailed content to `references/` and linking to it

**Real-world example**:
```markdown
# Before (800+ lines in SKILL.md)
## Configuration Option A
[200+ lines: detailed config, examples, troubleshooting...]
## Configuration Option B  
[200+ lines: different approach, examples, edge cases...]
## Environment Variables
[150+ lines: all variables with descriptions...]
## Production Best Practices
[200+ lines: security, monitoring, optimization...]

# After (300 lines in SKILL.md + 2,400 lines in reference files)
## Configuration Options

### Option A: [Brief Description]
Quick start command here...
📄 **Complete Guide**: [references/option-a-config.md](references/option-a-config.md)

### Option B: [Brief Description]
Quick start command here...
📄 **Complete Guide**: [references/option-b-config.md](references/option-b-config.md)

## Reference Guides
- [references/environment-variables.md](references/environment-variables.md) - Complete variable reference
- [references/production-best-practices.md](references/production-best-practices.md) - Security, HA, monitoring
- [references/troubleshooting.md](references/troubleshooting.md) - Common issues & solutions
```

**Result**: SKILL.md is 62% shorter, but total documentation GREW from 800 to 2,700 lines!

Your Skill shares a limited context window with system prompts, conversation history, and other Skills. Keep SKILL.md short by **moving details to reference files**, not by removing them.

**Assume Claude is already smart** — only add information Claude wouldn't know, or project-specific rules it must follow.

### Set the Right Degree of Freedom

Match instruction specificity to task risk:

- **High freedom** (heuristics and goals) for flexible tasks.
- **Medium freedom** (templates or pseudocode) when a preferred pattern exists.
- **Low freedom** (exact scripts/commands) for fragile or high-stakes operations.

### Test Across Models

Skills are model-sensitive. Verify your Skill works with all models you intend to use and adjust detail level as needed.

### Design Philosophy (Supplement)

**Composability**: Skills work alongside others, not in isolation.

**Portability**: Works identically across Claude.ai, Claude Code, and API.

**Specificity**: Clear triggering conditions prevent over/under-activation.

## Required File Structure

```
your-skill-name/              # kebab-case ONLY
├── SKILL.md                  # Required - exact spelling, case-sensitive
├── scripts/                  # Optional - executable code
│   ├── validate.py
│   └── process.sh
├── references/               # Optional - documentation
│   ├── api-guide.md
│   └── examples/
└── assets/                   # Optional - templates, images
    └── template.md
```

## YAML Frontmatter: Critical Rules

### Minimal Required Format

```yaml
---
name: your-skill-name
description: What it does. Use when user asks to [specific phrases].
---
```

### Field Requirements

**name** (required):
- Max 64 characters
- Lowercase letters, numbers, hyphens only
- Use kebab-case: `notion-project-setup` ✅
- No spaces: `Notion Project Setup` ❌
- No underscores: `notion_project_setup` ❌
- No capitals: `NotionProjectSetup` ❌
- Must match folder name
- Cannot contain reserved words: `anthropic`, `claude`

**description** (required):
- MUST include BOTH what AND when
- Write in third person (not "I" or "you")
- Structure: `[What it does] + [When to use it] + [Key capabilities]`
- Under 1024 characters
- No XML tags (< or >)
- Include specific user phrases
- Mention relevant file types

✅ Good Examples:
```yaml
description: Analyzes Figma design files and generates developer handoff documentation. Use when user uploads .fig files, asks for "design specs", "component documentation", or "design-to-code handoff".

description: Manages Linear project workflows including sprint planning, task creation, and status tracking. Use when user mentions "sprint", "Linear tasks", "project planning", or asks to "create tickets".
```

❌ Bad Examples:
```yaml
description: Helps with projects.  # Too vague

description: Creates sophisticated multi-page documentation systems.  # Missing triggers

description: Implements the Project entity model with hierarchical relationships.  # Too technical
```

**license** (optional):
- Use for open-source skills: `MIT`, `Apache-2.0`

**compatibility** (optional):
- 1-500 characters
- Indicate environment requirements

**metadata** (optional):
- Custom key-value pairs
- Suggested: `author`, `version`, `mcp-server`

### Security Restrictions

**FORBIDDEN**:
- XML angle brackets (< >)
- Skills with "claude" or "anthropic" in name (reserved)

## Writing Effective Instructions

### Recommended Structure Template

Your SKILL.md should follow this structure:

**Frontmatter Section**:
```yaml
---
name: your-skill
description: [What it does + When to use it]
---
```

**Main Content**:
- Brief introduction paragraph
- Step-by-step instructions with examples
- Common usage examples
- Troubleshooting section

**Example Structure**:
- Step 1: Define the action
- Step 2: Show code/command examples
- Step 3: Describe expected results

See the "Real-World Examples" section below for complete, working examples.

### Best Practices for Instructions

✅ **Stay Faithful to Source Material**

When creating a skill from existing docs (README, SDK reference, etc.), treat the source as the single source of truth. Do not fill gaps with assumed or "likely" content. If information is missing, omit it or leave a TODO placeholder — never hallucinate.

✅ **Be Specific and Actionable**

Good:
```
Run `python scripts/validate.py --input {filename}` to check data format.
If validation fails, common issues include:
- Missing required fields (add them to the CSV)
- Invalid date formats (use YYYY-MM-DD)
```

Bad:
```
Validate the data before proceeding.
```

✅ **Include Error Handling**

```markdown
## Common Issues

### MCP Connection Failed

If you see "Connection refused":
1. Verify MCP server is running: Check Settings > Extensions
2. Confirm API key is valid
3. Try reconnecting: Settings > Extensions > [Service] > Reconnect
```

✅ **Reference Bundled Resources Clearly**

```
Before writing queries, consult `references/api-patterns.md` for:
- Rate limiting guidance
- Pagination patterns
- Error codes and handling
```

✅ **Use Progressive Disclosure**

Keep SKILL.md focused on core instructions. **Move detailed documentation to `references/` and link to it.**

**Example**:
```markdown
## Database Configuration

For complete configuration guides, see:
- [PostgreSQL Setup](references/postgresql-config.md) — Full connection strings, tuning, backups
- [MongoDB Setup](references/mongodb-config.md) — Replica sets, sharding, monitoring
```

**Don't**: Put all 500 lines of database configuration directly in SKILL.md  
**Do**: Create focused reference files and link to them

## Progressive Disclosure Patterns

Treat SKILL.md as a table of contents and keep details in reference files.

### Reference Files (Explicit Index)

The following reference files are available and should be read when the task requires that level of detail:

- [references/progressive-disclosure.md](references/progressive-disclosure.md) — patterns, rules, and anti-patterns
- [references/real-world-examples.md](references/real-world-examples.md) — full example skills and workflows
- [references/workflows-and-feedback.md](references/workflows-and-feedback.md) — workflows, checklists, and validation loops
- [references/mcp-integration.md](references/mcp-integration.md) — MCP tool naming, dependency declaration, and error handling
- [references/troubleshooting.md](references/troubleshooting.md) — common failure modes and fixes

## Real-World Examples

See [references/real-world-examples.md](references/real-world-examples.md) for complete examples.

## Common Use Case Patterns (Concise)

1. **Sequential workflows**: explicit order, dependencies, and validation.
2. **Multi-MCP coordination**: phase separation and data handoffs.
3. **Iterative refinement**: quality criteria + validate → fix → repeat.

See [references/workflows-and-feedback.md](references/workflows-and-feedback.md) for full workflow patterns.

## Testing Your Skill

### Three-Phase Testing Approach

**1. Triggering Tests**

Goal: Ensure skill loads at the right times

✅ Should trigger:
- Obvious task requests
- Paraphrased requests
- Related file type mentions

❌ Should NOT trigger:
- Unrelated topics
- Generic requests

**2. Functional Tests**

Goal: Verify correct outputs

Check:
- Valid outputs generated
- API calls succeed
- Error handling works
- Edge cases covered

**3. Performance Comparison**

Goal: Prove improvement over baseline

Compare:
- Message count
- Token consumption
- API call failures
- User corrections needed

## Troubleshooting Guide

Details and common fixes are in [references/troubleshooting.md](references/troubleshooting.md).

## Skills + MCP Integration

If you use MCP tools, declare dependencies in metadata and provide deterministic workflows using fully qualified tool names. See [references/mcp-integration.md](references/mcp-integration.md) for workflow and error handling guidance.

## Length of Skill.md

**Target: Keep SKILL.md under 500 lines**

When approaching this limit:
1. ✅ **Move detailed content to `references/` files**
2. ✅ **Add links in SKILL.md to those reference files**
3. ❌ **DON'T delete important information**

Think of SKILL.md as a **navigation hub** that points to detailed documentation, not as the place where all documentation must live.

## Plugin Distribution & Marketplace

To package your skill for easy installation via Claude Code Plugin Marketplace or other coding agents, create a `.claude-plugin/` directory with proper metadata.

**Complete guide**: See [plugin-distribution.md](references/plugin-distribution.md) for:
- Creating `marketplace.json` (recommended) or legacy `plugin.json` format
- Testing installation locally and from GitHub
- Publishing to Claude Code marketplace
- Version management and changelog best practices
- Security considerations for public skills

**Quick start example** (`marketplace.json`):
```json
{
  "name": "your-repository-name",
  "owner": {
    "name": "Your Name",
    "email": "contact@example.com"
  },
  "metadata": {
    "description": "Collection description",
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "your-skill-name",
      "source": "./skills/your-skill-name",
      "description": "Brief description matching SKILL.md",
      "version": "1.0.0",
      "repository": "https://github.com/username/repo",
      "license": "MIT",
      ...
    }
  ]
}
```

This enables one-command installation: `claude skill add --from https://github.com/username/repo`

## Distribution Checklist

Before publishing:

- ✅ Folder named in kebab-case
- ✅ SKILL.md exists with proper frontmatter
- ✅ `.claude-plugin/marketplace.json` created with all required fields
- ✅ marketplace.json plugin `name` matches skill directory name
- ✅ marketplace.json plugin `source` path is correct
- ✅ Tested triggering on 10+ queries
- ✅ Functional tests pass
- ✅ README.md in repo root (not in skill folder)
- ✅ Installation instructions clear (include `claude skill add` command)
- ✅ Screenshots/examples included
- ✅ License specified
- ✅ Version in metadata and plugin.json match
- ✅ Tested installation: `claude skill add --from ./`
- ✅ Tested installation: `claude skill add --from <github-url>`

## Quick Reference: Common Mistakes

| Issue | Wrong | Right |
|-------|-------|-------|
| File name | skill.md, SKILL.MD | SKILL.md |
| Folder name | My_Skill, MySkill | my-skill |
| Description | "Helps with tasks" | "Creates sprint plans. Use when..." |
| Frontmatter | No delimiters | Wrapped in `---` |
| Instructions | Vague guidance | Specific steps with examples |
| Structure | README.md in folder | Only SKILL.md |

## Resources

- **Skills Overview**: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- **Best Practices**: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- **MCP Docs**: https://modelcontextprotocol.io

---

**Remember**: Skills are living documents. Plan to iterate based on user feedback, triggering behavior, and execution results.
