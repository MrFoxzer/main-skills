---
name: review-pr
description: Reviews pull requests for bugs, security issues, and code quality. Use when reviewing PRs or code changes.
---

# Review Checklist

When reviewing a PR or set of code changes, systematically check each of the following:

1. **Check security vulnerabilities** — Look for XSS, SQL injection, command injection, hardcoded secrets/API keys, and other OWASP top 10 issues. Flag any credentials, tokens, or passwords in the diff.

2. **Look for breaking API changes** — Identify any changes to function signatures, API endpoints, response formats, or database schemas that could break existing consumers.

3. **Verify test coverage** — Check if new code has corresponding tests. Flag untested edge cases, error paths, and critical business logic.

4. **Flag hardcoded secrets** — Scan for API keys, passwords, tokens, connection strings, or any sensitive data that should be in environment variables.

5. **Suggest performance fixes** — Identify N+1 queries, unnecessary re-renders, missing indexes, large bundle imports, unoptimized images, or blocking operations that could be async.

## Output Format

For each issue found, report:
- **File & line**: exact location
- **Severity**: Critical / Warning / Info
- **Issue**: what's wrong
- **Fix**: suggested resolution

Summarize with a pass/fail recommendation and list of required changes before merge.
