---
name: security-audit
description: Scan code for security vulnerabilities, exposed secrets, and unsafe patterns. Use when auditing code security or before deploying.
---

# Security Audit Checklist

## 1. Secrets & Credentials

- Scan all files for API keys, tokens, passwords, and connection strings
- Check `.env` files are in `.gitignore`
- Verify no secrets in git history: `git log -p --all -S 'password\|secret\|api_key\|token'`
- Check for hardcoded URLs with credentials embedded

## 2. Input Validation

- All user inputs are sanitized before use
- SQL queries use parameterized statements (no string concatenation)
- HTML output is escaped to prevent XSS
- File uploads validate type, size, and content
- URL parameters are validated and sanitized

## 3. Authentication & Authorization

- Passwords are hashed (bcrypt, argon2), never stored in plaintext
- Session tokens are secure, httponly, and samesite
- API endpoints verify authentication before processing
- Role-based access controls are enforced server-side

## 4. Dependencies

- Check for known vulnerabilities: `npm audit` or `pip audit`
- Verify dependencies are from trusted sources
- Lock files are committed and up to date

## 5. Network & Transport

- All external requests use HTTPS
- CORS headers are restrictive (not wildcard `*` in production)
- Rate limiting is in place for public endpoints
- Error messages don't leak stack traces or internal details

## Output

Report findings as:
- **CRITICAL**: Must fix before deploy (exposed secrets, SQL injection, etc.)
- **HIGH**: Should fix soon (missing input validation, weak auth)
- **MEDIUM**: Recommended fixes (dependency updates, missing headers)
- **LOW**: Best practice improvements
