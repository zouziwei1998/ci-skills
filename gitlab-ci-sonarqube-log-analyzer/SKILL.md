---
name: gitlab-ci-sonarqube-log-analyzer
description: Reads GitLab CI Job logs for SonarQube scans, identifies root causes of scan failures or quality gate failures, analyzing SonarScanner error output, quality gate status, and rule violation summaries.
---

## SonarQube Scan Analysis Report

### Objective:
Reads GitLab CI Job logs for SonarQube scans, identifies root causes of scan failures or quality gate failures, analyzing SonarScanner error output, quality gate status, and rule violation summaries.

### Input Log Format:
Standard GitLab CI Job logs containing SonarScanner output.

### Analysis Steps and Key Patterns:
1.  Search for "ERROR:" or "FATAL:" to identify critical SonarScanner errors.
2.  Look for "Quality Gate status:" to determine the quality gate outcome.
3.  If quality gate failed, identify "Failed conditions:" section to list specific violated rules.
4.  Extract "WARN:" or "INFO:" messages related to analysis configuration, file exclusions, or connectivity issues.
5.  Identify patterns like "Not authorized", "Connection refused", "Timeout" for environment/network issues.

### Output Report Template:

```markdown
## SonarQube Scan Analysis Report

**Scan Job Status:** [SUCCESS/FAILURE]
**Quality Gate Status:** [PASSED/FAILED]

### Summary:
[A concise summary of the analysis findings, e.g., "SonarQube scan failed due to a timeout during analysis phase." or "Quality Gate failed due to new critical issues introduced."]

### Detected Issues:
- **Error Type:** [e.g., SonarScanner Error, Quality Gate Failure, Connectivity Issue, Configuration Error]
- **Root Cause:** [Detailed explanation of the root cause]
- **Key Log Snippets:**
  ```
  [Relevant log lines with errors/warnings/quality gate status]
  ```

### Recommended Actions:
- [Specific steps to resolve the identified issue, e.g., "Check network connectivity to SonarQube server.", "Review SonarQube project configuration.", "Address reported critical issues in the code."]
```
