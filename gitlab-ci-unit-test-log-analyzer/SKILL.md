---
name: gitlab-ci-unit-test-log-analyzer
description: Reads GitLab CI Job logs for unit tests (e.g., JUnit, pytest), determines reasons for test failures, extracts failed test case names, assertion errors, and exception stack traces, categorizing them as code errors, environment issues, or missing dependencies.
---

## Unit Test Analysis Report

### Objective:
Reads GitLab CI Job logs for unit tests (e.g., JUnit, pytest), determines reasons for test failures, extracts failed test case names, assertion errors, and exception stack traces, categorizing them as code errors, environment issues, or missing dependencies.

### Input Log Format:
Standard GitLab CI Job logs containing test runner output (JUnit, pytest, etc.).

### Analysis Steps and Key Patterns:
1.  Search for keywords like "FAILURES!", "Errors:", "FAILED (failures=", "AssertionError", "Exception" to quickly locate test failure sections.
2.  Extract failed test case names/methods.
3.  Identify assertion error messages and full exception stack traces for detailed debugging.
4.  Look for patterns indicating environmental problems: "command not found", "permission denied", "connection refused", "out of memory".
5.  Identify dependency-related issues: "ModuleNotFound", "ImportError", "Dependency resolution failed".
6.  Categorize failures into "Code Error", "Environment Issue", "Dependency Issue".

### Output Report Template:

```markdown
## Unit Test Analysis Report

**Test Job Status:** [SUCCESS/FAILURE]
**Total Tests:** [NUMBER]
**Failed Tests:** [NUMBER]

### Summary:
[A concise summary of the analysis findings, e.g., "Unit tests failed due to multiple assertion errors in business logic." or "Tests failed due to missing test dependencies."]

### Detected Test Failures:

#### [Category: Code Error / Environment Issue / Dependency Issue]
- **Failed Test Case:** [Test case name/method]
- **Error Type:** [e.g., AssertionError, TypeError, IndexError]
- **Error Message/Snippet:**
  ```
  [Relevant error message or code snippet from the log]
  ```
- **Stack Trace (if available):**
  ```
  [Relevant stack trace lines]
  ```
  *(Repeat for each failed test)*

### Recommended Actions:
- [Specific steps to resolve the identified issue, e.g., "Review the failing test cases and associated code.", "Ensure all test dependencies are correctly installed.", "Check the CI environment configuration."]
```
