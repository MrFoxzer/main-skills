# Main Skills - Claude Code Session Optimization Kit

A complete, shareable collection of **skills**, **plugin configurations**, **MCP connections**, and **token optimization strategies** for Claude Code sessions.

Drop these into any `.claude/skills/` directory to get instant access to battle-tested workflows.

## What's Included

### Skills (13 Custom SKILL.md Files)
| Skill | Trigger | Purpose |
|-------|---------|---------|
| `frontend-design` | Building/redesigning any UI | 2026 premium dark design system (aurora, glassmorphism, bento grids) |
| `deploy-netlify` | Deploying sites | Pre-deploy checks, CLI commands, post-deploy verification |
| `new-website` | Creating a site from scratch | Full scaffold: HTML boilerplate, file structure, GitHub + Netlify setup |
| `review-pr` | Reviewing code changes | Security, breaking changes, test coverage, secrets, performance |
| `security-audit` | Auditing code security | Secrets, input validation, auth, dependencies, network |
| `seo-check` | Optimizing search rankings | Meta tags, structure, technical SEO, local SEO, Core Web Vitals |
| `website-audit` | Checking website quality | HTML validity, broken links, accessibility, mobile, performance |
| `git-cleanup` | Repo maintenance | Branch cleanup, worktree pruning, repo health checks |
| `lead-scraper` | Business lead generation | Python scraping, data validation, outreach campaigns |
| `performance-check` | Diagnosing slow pages | Page load, images, JS bundles, CSS, caching, Core Web Vitals |
| `test-coverage` | Checking test quality | Framework detection, coverage analysis, critical path identification |
| `playwright-testing` | Browser automation/testing | Web scraping, E2E tests, screenshots, form automation |
| `mcp-builder` | Building MCP integrations | Server templates, configuration, common servers, debugging |

### Configs
- `plugins.json` - Recommended Claude Code plugins
- `mcp-servers.md` - MCP server connection guide
- `launch-servers.json` - Dev server templates for preview

### Guides
- `token-optimization.md` - How to run lean, efficient sessions
- `session-setup.md` - Ideal CLAUDE.md template and memory structure
- `skill-priority-map.md` - Which skills to invoke and when

## Quick Install

```bash
# Clone into your .claude directory
git clone https://github.com/MrFoxzer/main-skills.git /tmp/main-skills-install

# Copy skills
cp -r /tmp/main-skills-install/skills/* ~/.claude/skills/

# Copy configs (review and customize first)
cat /tmp/main-skills-install/configs/plugins.json
# Then merge into ~/.claude/settings.json

# Clean up
rm -rf /tmp/main-skills-install
```

## How Skills Work

Each skill is a `SKILL.md` file following the [SKILL.md Universal Standard](https://agentskills.io/specification):
- **Auto-triggers** based on the `description` field matching your task
- **On-demand** via `/skill-name` slash command
- **Portable** across 16+ AI coding tools (Claude Code, Cursor, Copilot, Codex, etc.)

## Token Optimization Philosophy

> Use tokens wisely, not wastefully. Every token should move the task forward.

See `guides/token-optimization.md` for the full strategy.
