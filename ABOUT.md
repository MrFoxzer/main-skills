# About Main Skills

## What Is This?

This is a **complete, plug-and-play optimization kit** for Claude Code (and compatible AI coding tools). It contains everything you need to make every AI coding session fast, efficient, and consistent — without wasting tokens on repetition, re-discovery, or ad-hoc workflows.

Think of it as your AI coding assistant's "muscle memory."

## Who Is This For?

- **Developers** who use Claude Code, Cursor, GitHub Copilot, or any SKILL.md-compatible AI coding tool
- **Agencies and freelancers** who build websites, apps, and automations regularly
- **Power users** who want their AI assistant to understand their workflow from the first message
- **Anyone** tired of re-explaining the same preferences every session

## What's Inside

### `/skills/` — 13 Battle-Tested Skills
Each skill is a focused SKILL.md file that teaches your AI assistant a specific workflow. When you say "deploy this site," the `deploy-netlify` skill fires and follows a proven checklist. No improvising, no forgetting steps.

| Category | Skills |
|----------|--------|
| **Design & Build** | `frontend-design`, `new-website` |
| **Quality Assurance** | `review-pr`, `security-audit`, `website-audit`, `seo-check`, `performance-check`, `test-coverage` |
| **Automation** | `playwright-testing`, `lead-scraper` |
| **Infrastructure** | `deploy-netlify`, `git-cleanup`, `mcp-builder` |

### `/configs/` — Plugin & Connection Templates
Pre-configured settings for:
- **11 Claude Code plugins** with descriptions of what each does
- **6 MCP server connections** (browser automation, research, scraping, design)
- **Dev server templates** for previewing your work

### `/guides/` — Optimization Strategies
- **Token Optimization** — Concrete techniques to cut waste and maximize output
- **Session Setup** — Directory structure, CLAUDE.md template, memory system design
- **Skill Priority Map** — Decision tree for which skills to use when

## How It Works

1. **Skills auto-trigger** — The AI reads skill descriptions and activates the right one based on your task
2. **Configs eliminate setup** — Plugins and connections are pre-defined, just copy and customize
3. **Guides teach the system** — Your CLAUDE.md and memory files give the AI instant context about you
4. **Everything compounds** — Each session builds on the last through persistent memory

## The SKILL.md Standard

These skills follow the [SKILL.md Universal Standard](https://agentskills.io/specification) — an open format adopted by 16+ AI coding tools including Claude Code, Cursor, GitHub Copilot, VS Code, JetBrains, Gemini CLI, and more.

**Key properties:**
- Portable across tools (same file works everywhere)
- Progressive disclosure (only loads what's needed)
- Version-controlled (commit to Git, share with teams)
- Auto-triggering (matches tasks by description)

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/MrFoxzer/main-skills.git

# 2. Copy skills to your Claude Code setup
cp -r main-skills/skills/* ~/.claude/skills/

# 3. Review and merge plugin config
# Compare main-skills/configs/plugins.json with your ~/.claude/settings.json

# 4. Read the guides
cat main-skills/guides/token-optimization.md
cat main-skills/guides/session-setup.md

# 5. Set up your CLAUDE.md using the template in guides/session-setup.md
```

## Philosophy

> **Tokens are currency. Spend them on action, not discovery.**

Every piece of this kit exists to eliminate one of these wastes:
- **Re-explanation** — Skills carry knowledge forward
- **Re-discovery** — Memory stores what you've learned
- **Improvisation** — Checklists prevent missed steps
- **Sequential work** — Parallel agents multiply throughput
- **Permission friction** — Pre-approved operations skip prompts

## Contributing

Found a workflow that saves tokens? Add a skill! The format is simple:

```
skills/your-skill/
└── SKILL.md    # Frontmatter (name + description) + instructions
```

See any existing skill for the pattern. Keep it under 500 lines.

## License

MIT — Use it, fork it, share it.
