# Plugin Distribution & Marketplace

This reference explains how to package skills for easy distribution through Claude Code Plugin Marketplace and other coding agent ecosystems.

## Why Create a Plugin Package?

A `.claude-plugin/` directory with `marketplace.json` enables:

- **One-command installation**: `claude skill add --from <repo-url>`
- **Marketplace discovery**: Lists your skill in Claude Code's plugin catalog
- **Cross-platform compatibility**: Works with Claude Code, Claude CLI, and other skill-compatible agents
- **Metadata standardization**: Consistent format for authors, versions, and dependencies

## Directory Structure

```
your-skill-repo/
├── .claude-plugin/
│   ├── marketplace.json     # Required: marketplace listing metadata
│   └── plugin.json          # Optional: legacy format (deprecated)
├── skills/
│   └── your-skill-name/
│       ├── SKILL.md         # Required: skill instructions
│       └── references/      # Optional: additional files
├── README.md
└── LICENSE
```

**Important**: Use `marketplace.json` for new projects. The `plugin.json` format is legacy and may be deprecated in future versions.

## Creating marketplace.json

### Required Structure

**Important**: Use `marketplace.json` for new projects. The `plugin.json` format is legacy and may be deprecated in future versions.

## Creating marketplace.json

### Required Structure

Create `.claude-plugin/marketplace.json` with the following structure:

```json
{
  "name": "your-repository-name",
  "owner": {
    "name": "Your Name or Organization",
    "email": "contact@example.com"
  },
  "metadata": {
    "description": "Brief description of the skill collection",
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "your-skill-name",
      "source": "./skills/your-skill-name",
      "description": "What the skill does and when to use it (should match SKILL.md frontmatter)",
      "version": "1.0.0",
      "author": {
        "name": "Your Name",
        "email": "contact@example.com"
      },
      "homepage": "https://github.com/username/repo",
      "repository": "https://github.com/username/repo",
      "license": "MIT",
      "keywords": [
        "relevant",
        "search",
        "terms"
      ],
      "category": "Development Tools"
    }
  ]
}
```

### Top-Level Fields

**name** (required):
- Repository or collection name
- Usually matches your GitHub repository name
- Used for identification in marketplace

**owner** (required):
- Publisher information
- `name`: Person or organization publishing
- `email`: Contact email for support

**metadata** (required):
- `description`: Overall description of what the skill collection provides
- `version`: Version of the entire skill collection

### Plugin Entry Fields

Each entry in the `plugins` array represents one skill:

**name** (required):
- Must match the skill directory name in `skills/`
- Use lowercase with hyphens (e.g., `pdf-processing`)
- Maximum 64 characters
- Cannot contain reserved words: "anthropic", "claude"

**source** (required):
- Relative path from repository root to the skill directory
- Format: `./skills/your-skill-name`
- Points to the directory containing SKILL.md

**description** (required):
- Should match or closely align with SKILL.md frontmatter description
- Include what the skill does AND when to use it
- Maximum 1024 characters
- Used for skill discovery

**version** (required):
- Skill's individual version
- Follow [Semantic Versioning](https://semver.org/)
- Can differ from the collection's metadata version
- Format: MAJOR.MINOR.PATCH

**author** (required):
- Skill author (can differ from owner)
- `name`: Author name
- `email`: Author contact

**homepage** (required):
- URL to project homepage or documentation
- Usually your GitHub repository URL

**repository** (required):
- URL to source code repository
- Must be accessible for `claude skill add` to work
- Usually GitHub, GitLab, or similar

**license** (required):
- SPDX license identifier (e.g., "MIT", "Apache-2.0")
- Must have corresponding LICENSE file in repository

**keywords** (required):
- Array of relevant search terms for marketplace discovery
- Include: domain, use case, technologies, frameworks
- Example: `["pdf", "text-extraction", "forms", "document-processing"]`

**category** (optional but recommended):
- Helps organize skills in marketplace
- Common categories:
  - `Development Tools`
  - `Data Analysis`
  - `Documentation`
  - `Testing & QA`
  - `DevOps & CI/CD`
  - `Security`
  - `Code Quality`

## Multiple Skills in One Repository

The `marketplace.json` format supports multiple skills in a single repository:

```json
{
  "name": "my-skill-collection",
  "owner": {
    "name": "MyOrg",
    "email": "team@myorg.com"
  },
  "metadata": {
    "description": "Collection of productivity skills",
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "pdf-processing",
      "source": "./skills/pdf-processing",
      "description": "Extract and analyze PDF documents",
      "version": "1.2.0",
      ...
    },
    {
      "name": "excel-analysis",
      "source": "./skills/excel-analysis",
      "description": "Analyze spreadsheets and generate reports",
      "version": "1.0.3",
      ...
    }
  ]
}
```

Users can then install:
- All skills: `claude skill add --from https://github.com/myorg/repo`
- Specific skill: `claude skill add --from https://github.com/myorg/repo#pdf-processing`

## Legacy plugin.json Format

The older `plugin.json` format (single skill per repository) is still supported but deprecated:

```json
{
  "name": "your-skill-name",
  "description": "Brief description",
  "version": "1.0.0",
  "author": {
    "name": "Author Name",
    "email": "contact@example.com"
  },
  "homepage": "https://github.com/username/repo",
  "repository": "https://github.com/username/repo",
  "license": "MIT",
  "keywords": ["keyword1", "keyword2"]
}
```

**Migration advice**: If you have an existing `plugin.json`, migrate to `marketplace.json` format. The new format offers:
- Support for multiple skills per repository
- Better categorization
- More explicit source path
- Clearer separation between collection and individual skill metadata

## Complete Example

Based on this repository's actual marketplace.json:

```json
{
  "name": "agent-skills-best-practices",
  "owner": {
    "name": "FeatBit",
    "email": "contact@featbit.co"
  },
  "metadata": {
    "description": "Expert guidance for creating, scaffolding, and reviewing high-quality Agent Skills. Teaches YAML frontmatter, progressive disclosure, source fidelity, MCP integration, testing, and distribution — aligned to official best practices.",
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "agent-skills-best-practices",
      "source": "./skills/agent-skills-best-practices",
      "description": "Expert guidance for creating, scaffolding, and reviewing Agent Skills (SKILL.md). Use when the user wants to create a new skill, generate a SKILL.md file, improve an existing skill, or asks about skill structure, frontmatter, triggers, testing, or distribution. Covers YAML formatting, progressive disclosure, MCP integration, reference file organization, source fidelity, and troubleshooting.",
      "version": "1.0.0",
      "author": {
        "name": "FeatBit",
        "email": "contact@featbit.co"
      },
      "homepage": "https://github.com/featbit/skills-build-best-practice",
      "repository": "https://github.com/featbit/skills-build-best-practice",
      "license": "MIT",
      "keywords": [
        "skills",
        "agent-skills",
        "best-practices",
        "skill-development",
        "SKILL.md",
        "scaffolding",
        "progressive-disclosure",
        "MCP",
        "claude-code",
        "coding-agent",
        "skill-building",
        "skill-review"
      ],
      "category": "Development Tools"
    }
  ]
}
```

## Optional Plugin Fields

The following optional fields can be added to individual plugin entries in `marketplace.json`:

### Dependencies

If your skill requires MCP servers or specific tools:

```json
{
  "name": "your-skill-name",
  "source": "./skills/your-skill-name",
  ...
  "dependencies": {
    "mcp-servers": [
      {
        "name": "github",
        "version": ">=1.0.0"
      }
    ]
  }
}
```

### Compatibility

Specify which coding agents support your skill:

```json
{
  "name": "your-skill-name",
  "source": "./skills/your-skill-name",
  ...
  "compatibility": {
    "claude-code": ">=0.1.0",
    "claude-cli": "*"
  }
}
```

### Configuration

If your skill needs configuration:

```json
{
  "name": "your-skill-name",
  "source": "./skills/your-skill-name",
  ...
  "config": {
    "api_endpoint": {
      "type": "string",
      "description": "API endpoint URL",
      "required": false
    }
  }
}
```

## Testing Plugin Installation

Before publishing, test the installation flow:

### Local Testing

```bash
# Test from local directory
claude skill add --from /path/to/your-skill-repo

# Verify installation
claude skill list | grep your-skill-name
```

### GitHub Testing

```bash
# Test from GitHub repository (requires public repo or access)
claude skill add --from https://github.com/username/your-skill-repo

# Test with specific branch
claude skill add --from https://github.com/username/repo#dev-branch

# Test installing specific skill from multi-skill repository
claude skill add --from https://github.com/username/repo#skill-name
```

### Validation Checklist

Before publishing:

- [ ] marketplace.json is valid JSON (use `jq . .claude-plugin/marketplace.json`)
- [ ] All required top-level fields are present (name, owner, metadata, plugins)
- [ ] All required plugin fields are present for each skill
- [ ] Plugin `name` matches skill directory name in `skills/`
- [ ] Plugin `source` path is correct (e.g., `./skills/your-skill-name`)
- [ ] Plugin `description` matches SKILL.md frontmatter description
- [ ] `repository` URL is accessible
- [ ] README.md includes installation instructions with `claude skill add` command
- [ ] LICENSE file exists and matches `license` field
- [ ] SKILL.md frontmatter is properly formatted
- [ ] Tested local installation: `claude skill add --from ./`
- [ ] Tested GitHub installation: `claude skill add --from <github-url>`
- [ ] Skill activates correctly when triggered
- [ ] All scripts execute without errors

## Distribution Channels

### 1. Claude Code Plugin Marketplace

**Submission** (if available):
- Fork the official plugin registry repository
- Add your plugin metadata
- Submit pull request with description
- Await review and approval

**Requirements**:
- Public GitHub repository
- Complete marketplace.json
- Quality SKILL.md with proper frontmatter
- Clear README with usage examples
- Open-source license

### 2. GitHub Repository

**Manual sharing**:
- Users install with: `claude skill add --from https://github.com/you/repo`
- Add installation badge to README
- Tag releases for version tracking

**Best practices**:
- Use GitHub Releases for version management
- Include `CHANGELOG.md` for version history
- Add GitHub Topics: `claude-skills`, `agent-skills`, your domain
- Enable GitHub Discussions for user support

### 3. Direct Distribution

**Zip file sharing**:
- Package skill directory: `zip -r my-skill.zip skills/my-skill/`
- Users unzip to `.claude/skills/` or project `.claude/skills/`
- Include README with manual installation steps

**Use case**: Internal team skills, private distributions

## Version Management

### Semantic Versioning

```
1.2.3
│ │ └─ PATCH: Bug fixes, typos, minor improvements
│ └─── MINOR: New features, content additions (backward-compatible)
└───── MAJOR: Breaking changes, skill restructuring
```

### Changelog Template

Create `CHANGELOG.md`:

```markdown
# Changelog

## [1.1.0] - 2026-02-08

### Added
- New reference file for advanced scenarios
- Examples for API integration

### Changed
- Improved error handling workflow
- Updated dependencies section

### Fixed
- Typo in validation script
- Incorrect file path in reference

## [1.0.0] - 2026-02-01

### Added
- Initial release
- Core skill functionality
- Basic documentation
```

### Git Tagging

```bash
# Create version tag
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0

# Users can install specific version
claude skill add --from https://github.com/you/repo#v1.0.0
```

## Maintenance Best Practices

### Update Frequency

- **Critical fixes**: As needed (security, major bugs)
- **Content updates**: Monthly or quarterly
- **Dependency updates**: When MCP servers or tools change
- **Version bumps**: Every significant improvement

### Issue Handling

Enable GitHub Issues:
- Bug reports: tracking problems users encounter
- Feature requests: gathering community input
- Questions: helping users understand the skill

Response template:

```markdown
Thank you for reporting! 

To help investigate:
1. Which coding agent are you using? (Claude Code, CLI, etc.)
2. What command triggered the skill?
3. Can you share the relevant SKILL.md section?
4. What was the expected vs actual behavior?
```

### Community Contributions

Accept pull requests for:
- Bug fixes in scripts or instructions
- New examples or use cases
- Documentation improvements
- Translation to other languages (if applicable)

Contribution guidelines:
1. Fork repository
2. Create feature branch
3. Make changes, test locally
4. Submit PR with clear description
5. Maintainer reviews and merges

## Security Considerations

### Code Review

Before publishing:
- Review all bundled scripts for security issues
- Avoid hardcoded credentials or sensitive data
- Validate file paths to prevent directory traversal
- Sanitize user inputs in scripts

### Supply Chain

- Pin dependency versions in instructions
- Document required packages clearly
- Warn about external network calls
- Recommend users audit before installation

### Disclosure

In README.md, include:

```markdown
## Security

This skill includes executable scripts. Before installation:
1. Review all files in `skills/your-skill/`
2. Check scripts for unexpected operations
3. Verify network access requirements

Report security issues to: security@example.com
```

## Marketing Your Skill

### README Enhancement

Include these sections:
- **Quick start**: Installation + first usage example
- **Features**: Bullet list of capabilities
- **Examples**: Real-world usage scenarios
- **Requirements**: MCP servers, packages, prerequisites
- **Contributing**: How others can help improve
- **License**: Clear license statement

### Demonstration

Create:
- **GIF/video**: Show skill in action
- **Blog post**: Deep dive into skill creation process
- **Tweet thread**: Highlight key features
- **Dev.to article**: Tutorial for similar skills

### Community Engagement

- Share on [Anthropic Discord](https://www.anthropic.com/discord)
- Post in Claude Code discussions
- Add to [awesome-copilot](https://github.com/github/awesome-copilot) lists
- Present at local coding agent meetups

## Troubleshooting Common Issues

### Plugin Not Found

**Problem**: `claude skill add` fails with "plugin not found"

**Solutions**:
- Verify `.claude-plugin/marketplace.json` exists at repository root
- Check JSON syntax: `jq . .claude-plugin/marketplace.json`
- Ensure repository is public or access token is set
- Try with explicit branch: `--from https://github.com/user/repo#main`

### Skill Not Activating

**Problem**: Skill installs but doesn't activate

**Solutions**:
- Check SKILL.md frontmatter has valid `name` and `description`
- Ensure `description` includes trigger keywords
- Verify skill directory name matches marketplace.json plugin `name`
- Test description specificity: make it more explicit about when to use

### Version Conflicts

**Problem**: Users report different behavior across versions

**Solutions**:
- Document breaking changes in CHANGELOG
- Use semantic versioning correctly
- Provide migration guide for major versions
- Consider maintaining LTS (long-term support) branches

## Checklist: Ready to Publish

Before making your skill public:

- [ ] `.claude-plugin/marketplace.json` created with all required fields
- [ ] marketplace.json plugin `name` matches skill directory name
- [ ] Version follows semantic versioning (1.0.0)
- [ ] Repository URL is public and accessible
- [ ] README.md includes installation command
- [ ] LICENSE file exists
- [ ] SKILL.md has valid YAML frontmatter
- [ ] At least 3-5 meaningful keywords in marketplace.json
- [ ] CHANGELOG.md created for version tracking
- [ ] Tested local installation: `claude skill add --from ./`
- [ ] Tested GitHub installation: `claude skill add --from <github-url>`
- [ ] Skill activates on expected prompts
- [ ] All scripts execute without errors
- [ ] Security review completed
- [ ] Documentation is clear and complete
- [ ] Examples are tested and working

## Next Steps

After publishing:

1. **Monitor adoption**: Track GitHub stars, issues, discussions
2. **Gather feedback**: Ask users what works, what doesn't
3. **Iterate**: Release updates based on real-world usage
4. **Share learnings**: Write about your skill creation process
5. **Support community**: Help users who encounter issues

Remember: A well-packaged skill is easier to adopt, maintain, and improve collaboratively.
