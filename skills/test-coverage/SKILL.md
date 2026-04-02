---
name: test-coverage
description: Verify test coverage and identify untested code paths. Use when checking test quality or before merging code.
---

# Test Coverage Check

## 1. Identify Test Framework

- Node/TypeScript: Jest, Vitest, Mocha
- Python: pytest, unittest
- Check `package.json` scripts or `pyproject.toml` for test commands

## 2. Run Tests

- Execute the test suite and capture results
- Note any failing tests (fix before proceeding)
- Check for skipped/pending tests that should be active

## 3. Coverage Analysis

- Run with coverage flag: `--coverage` (Jest/Vitest) or `--cov` (pytest)
- Target thresholds:
  - Statements: > 80%
  - Branches: > 75%
  - Functions: > 80%
  - Lines: > 80%

## 4. Critical Path Coverage

Prioritize test coverage for:
- Authentication and authorization logic
- Payment processing and financial calculations
- Data validation and sanitization
- API endpoints (request/response contracts)
- Error handling and edge cases
- Database operations (CRUD)

## 5. Missing Test Identification

- List functions/methods without any test coverage
- Identify branches (if/else, switch) not covered
- Flag error paths that are never tested
- Check that async/promise rejection paths are tested

## Output

Report:
- Overall coverage percentage
- Files with lowest coverage
- Critical untested code paths
- Recommended tests to add (with priority)
