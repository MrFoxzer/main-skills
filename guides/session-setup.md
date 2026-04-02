# Session Setup Guide

How to structure your Claude Code environment for instant, optimized sessions.

## Directory Structure

```
~/.claude/
├── settings.json              # Global plugins (see configs/plugins.json)
├── skills/                    # Drop SKILL.md folders here
│   ├── frontend-design/
│   │   └── SKILL.md
│   ├── deploy-netlify/
│   │   └── SKILL.md
│   └── ...
├── scheduled-tasks/           # Automated recurring agents
│   └── task-name/
│       └── SKILL.md
└── projects/
    └── -path-hash/
        ├── CLAUDE.md          # Project-specific instructions
        └── memory/
            ├── MEMORY.md      # Index of all memories
            ├── user_*.md      # User profile memories
            ├── feedback_*.md  # Behavioral corrections
            ├── project_*.md   # Project context
            └── reference_*.md # External system pointers

your-project/
├── CLAUDE.md                  # Main session primer
└── .claude/
    ├── settings.local.json    # Project permissions + MCP servers
    └── launch.json            # Dev server configs for preview
```

## CLAUDE.md Template

```markdown
# About the User
[Name] - [Role/businesses]. GitHub: [username].

# Preferences
- [Key behavioral preferences - deploy style, design system, coding patterns]
- [Communication style - terse, detailed, etc.]

# Projects in This Directory
## Project Name (`folder/`)
[Stack]. [One-line description].
- Live: [URL]
- Key integrations: [services]

# MCP Servers to Use
- [Server]: [When to use it]

# Skills Available
Located in `.claude/skills/`: [comma-separated list]
```

## Memory Structure

### MEMORY.md (Index File)
One line per memory, under 150 chars each. Max ~200 lines.
```markdown
- [User Profile](user_role.md) - Senior dev, prefers terse responses
- [Deploy Feedback](feedback_deploy.md) - Auto-deploy after verification
```

### Memory Types
- **user_*.md** — Role, expertise, preferences
- **feedback_*.md** — Corrections AND confirmations (both matter)
- **project_*.md** — Active work context, deadlines, goals
- **reference_*.md** — Where to find things in external systems

### What Makes Good Memory
- Saves future tokens by preventing re-discovery
- Includes WHY (so Claude can judge edge cases)
- Uses absolute dates (not "next Thursday")
- Gets updated when things change
- Gets deleted when no longer relevant

## Permissions (settings.local.json)

Pre-approve common operations to avoid permission prompts:
```json
{
  "permissions": {
    "allow": [
      "Bash(git add:*)",
      "Bash(git commit:*)",
      "Bash(git push:*)",
      "Bash(npm install:*)",
      "Bash(pip3 install:*)",
      "Bash(netlify deploy:*)"
    ]
  }
}
```

## Scheduled Tasks

For recurring automation (email campaigns, data archival, monitoring):
```
~/.claude/scheduled-tasks/task-name/SKILL.md
```

Configure with cron expressions in local timezone. Tasks auto-expire after 7 days in session-only mode, or persist with durable mode.
