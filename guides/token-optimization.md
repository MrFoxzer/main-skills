# Token Optimization Guide

How to run lean, efficient Claude Code sessions that maximize output while minimizing waste.

## Core Principles

### 1. Skills Over Repetition
Skills are loaded on-demand and only when triggered. Instead of re-explaining workflows every session, skills carry the knowledge forward. Each skill is ~200-500 lines loaded once, replacing thousands of tokens of back-and-forth.

### 2. Memory Over Re-Discovery
Use auto-memory (`~/.claude/projects/.../memory/`) to store:
- **User profile** — role, expertise, preferences (so Claude adapts instantly)
- **Feedback** — corrections and confirmations (so mistakes aren't repeated)
- **Project context** — what's being built and why (so Claude doesn't ask)
- **References** — where to find things (so Claude doesn't search)

What NOT to store: code patterns (read the code), git history (use git log), debugging solutions (they're in the commits).

### 3. CLAUDE.md as Session Primer
A well-structured CLAUDE.md eliminates the "getting to know you" phase. Include:
- Who you are (1-2 lines)
- Key preferences (auto-deploy, design system, coding style)
- Active projects (name, path, stack, live URL)
- Key accounts (no secrets — just which services are configured)
- Available MCP servers and skills

### 4. Parallel Agents for Independent Work
When tasks don't depend on each other, launch them simultaneously:
- Research + code exploration = parallel
- Build + test = sequential (test depends on build)
- Multiple file edits in different areas = parallel

### 5. Right Tool for the Job
| Need | Use | NOT |
|------|-----|-----|
| Read a file | `Read` tool | `cat` via Bash |
| Search files | `Glob` tool | `find` via Bash |
| Search content | `Grep` tool | `grep` via Bash |
| Edit a file | `Edit` tool | `sed` via Bash |
| Create a file | `Write` tool | `echo >` via Bash |
| Quick search | Direct Glob/Grep | Explore agent |
| Deep research | Explore agent | Manual multi-step search |

### 6. TodoWrite for Multi-Step Work
Track progress so you don't re-explain or lose context. Mark items complete immediately — don't batch.

### 7. Avoid Token Waste Patterns

**Don't:**
- Read files you just wrote (you know the content)
- Re-read files that haven't changed
- Ask clarifying questions when the answer is in memory/CLAUDE.md
- Add verbose comments, docstrings, or type annotations to unchanged code
- Summarize what you just did (the user sees the diff)
- Create README files unless asked
- Over-explore before acting on clear instructions

**Do:**
- Go straight to the action
- Use short, direct responses
- Read only the parts of files you need (use offset/limit)
- Trust internal code — only validate at system boundaries
- Use `find_and_replace_text` over `replace_text` for small edits

## Session Flow for Maximum Efficiency

```
1. CLAUDE.md loads → Claude knows who you are, what you're working on
2. Memory loads → Claude knows your preferences and past corrections
3. User gives task → Claude checks for matching skill
4. Skill triggers → Claude follows proven workflow (no improvising)
5. Parallel agents → Independent work runs simultaneously
6. Verification → Claude checks work before claiming done
7. Auto-deploy → No asking, just ship (per user preference)
```

## Measuring Efficiency

A well-optimized session should:
- Start executing within 1-2 messages (no lengthy Q&A)
- Use skills instead of ad-hoc approaches
- Complete tasks in fewer tool calls than unoptimized sessions
- Never repeat the same mistake (feedback memory prevents this)
- Never ask questions already answered in memory/CLAUDE.md
