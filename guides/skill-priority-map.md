# Skill Priority Map

Which skills to invoke and when. Skills are checked in priority order — process skills first, then implementation skills.

## Priority 1: Process Skills (HOW to approach)

These determine your workflow before any code is written:

| Trigger | Skill | What It Does |
|---------|-------|-------------|
| Any bug or test failure | `superpowers:systematic-debugging` | Structured root cause analysis before proposing fixes |
| Any feature or bugfix | `superpowers:test-driven-development` | Write tests first, then implement |
| Multi-step implementation | `superpowers:writing-plans` | Design approach before coding |
| Executing a plan | `superpowers:executing-plans` | Follow plan with review checkpoints |
| 2+ independent tasks | `superpowers:dispatching-parallel-agents` | Run agents concurrently |
| About to claim "done" | `superpowers:verification-before-completion` | Verify before committing |
| Completed feature branch | `superpowers:finishing-a-development-branch` | Decide merge/PR strategy |
| Starting creative work | `superpowers:brainstorming` | Explore requirements and design before building |

## Priority 2: Domain Skills (WHAT to build/check)

| Trigger | Skill | What It Does |
|---------|-------|-------------|
| Building/redesigning UI | `frontend-design` | 2026 premium design system tokens and patterns |
| Creating new site | `new-website` | Full scaffold with structure, SEO, deployment |
| Deploying to Netlify | `deploy-netlify` | Pre/post deploy checklist |
| Reviewing code changes | `review-pr` | Security, breaking changes, test coverage |
| Before deploying | `security-audit` | Secrets, input validation, auth, dependencies |
| Optimizing SEO | `seo-check` | Meta tags, structure, technical SEO, local SEO |
| Checking site quality | `website-audit` | HTML, links, a11y, mobile, performance |
| Diagnosing slow pages | `performance-check` | Load times, bundles, images, Core Web Vitals |
| Checking test quality | `test-coverage` | Framework detection, coverage analysis |
| Browser automation | `playwright-testing` | Scraping, E2E tests, screenshots |
| Building MCP servers | `mcp-builder` | Templates, configuration, debugging |
| Repo maintenance | `git-cleanup` | Branch cleanup, worktree pruning |
| Lead generation | `lead-scraper` | Python scraping, validation, outreach |

## Decision Tree

```
User gives task
  ├── Is it a bug? → systematic-debugging first
  ├── Is it creative/new? → brainstorming first
  ├── Is it multi-step? → writing-plans first
  ├── Are there 2+ independent parts? → dispatching-parallel-agents
  └── Is it a single clear task? → Jump to domain skill

During implementation:
  ├── Writing code? → Check for matching domain skill
  ├── Multiple files? → Consider parallel agents
  └── About to finish? → verification-before-completion

After implementation:
  ├── Tests pass? → finishing-a-development-branch
  └── Tests fail? → systematic-debugging
```

## Plugin-Provided Skills (Auto-Available)

These come from enabled plugins and activate automatically:
- **superpowers** — All process skills above
- **aikido** — Security scanning on code changes
- **chrome-devtools-mcp** — Browser debugging, a11y, LCP optimization
- **agent-sdk-dev** — Agent SDK app verification (TS + Python)

## Anti-Patterns

- Skipping brainstorming for "simple" features (they're never simple)
- Skipping verification before claiming done
- Using domain skills without process skills (build without a plan)
- Manually doing what a skill automates
