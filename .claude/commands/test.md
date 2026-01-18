---
description: Run tests and fix failures
allowed-tools: ["Bash", "Edit", "Read", "Glob", "Grep"]
---

Run the Pest test suite and fix any failures:

1. Run `php artisan test` to execute all tests
2. If tests fail:
   - Analyze the failure output carefully
   - Read the failing test file to understand expected behavior
   - Read the relevant source code being tested
   - Fix the issue (prefer fixing source code over changing tests unless the test is wrong)
   - Re-run the specific failing test with `php artisan test --filter=TestName`
3. Repeat until all tests pass
4. Run the full suite one final time to confirm

If fixing a test requires schema changes, run migrations separately before re-running tests.
