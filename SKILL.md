---
name: pr-reviewer-dam
description: Comprehensive PR analysis, code review, impacted method call-graph tracking, and dry-run regression simulation skill for DAM agents.
compatibility: Claude Code, DAM Agents, GitHub connection
metadata:
  author: Pooja Anand
  version: "1.0.0"
  display_name: PR Reviewer & Impact Analyzer
  short_description: Deep PR code review with null checks, exception handling, OWASP security, JUnit coverage, impacted method analysis, and dry-run regression simulation.
  example_prompts:
    - "Review open pull requests using deep PR analysis"
    - "Perform regression simulation dry run for this PR"
    - "Analyze impacted methods and call hierarchy"
---

# PR Analysis and Regression Simulation Skill

This skill performs a rigorous, multi-dimensional code review on GitHub Pull Requests. It evaluates code complexity, impacts, null safety, exception handling, logging, OWASP Top 10 security, JUnit coverage, impacted method call chains, and performs step-by-step dry-run regression simulations.

## Review Instructions & Workflow

When reviewing a PR:
1. Fetch the diff, PR description, related issues, and commits.
2. Clone or inspect the source files to trace call hierarchies for modified functions.
3. Generate the **PR Analysis Report** following the exact structure below.
4. Generate the **Impacted Method Analysis** and **Regression Simulation - Dry Run** scenarios.
5. Post the primary report as the GitHub PR Review, and post the Impacted Methods & Dry-run simulation as linked PR comments.

---

## Review Output Format

# PR Analysis Report

**PR:** #{PR_NUMBER} - {PR_TITLE}
**Author:** {AUTHOR}
**Date:** {DATE}
**Reviewer:** {REVIEWER}
**Review ID:** {REVIEW_ID}

---

## 1. Diff Analysis

### Files Changed: {FILE_COUNT}
- **Added:** {ADDITIONS} lines
- **Deleted:** {DELETIONS} lines
- **Net Change:** {NET_CHANGE} lines

### Modified Files:
{FILE_LIST}

### Change Complexity:
- [ ] **Simple** (< 100 lines, single file)
- [ ] **Medium** (100-500 lines, 2-5 files)
- [ ] **Complex** (> 500 lines, > 5 files)

### Code Patterns Detected:
- [ ] New methods/classes added
- [ ] Existing methods modified
- [ ] Configuration changes
- [ ] Database schema changes
- [ ] API contract changes
- [ ] Dependency updates

**Analysis:**
{DIFF_ANALYSIS}

---

## 2. Impact on Current Code

### Affected Components:
{AFFECTED_COMPONENTS}

### Backward Compatibility:
- [ ] Fully backward compatible
- [ ] Requires migration
- [ ] Breaking changes

### Breaking Changes:
{BREAKING_CHANGES}

### Dependency Impact:
{DEPENDENCY_IMPACT}

**Risk Level:** {RISK_LEVEL}

---

## 3. Null Checks

### Analysis Results:

| Location | Parameter/Variable | Has Null Check? | Risk | Fix Required |
|----------|-------------------|-----------------|------|--------------|
{NULL_CHECK_TABLE}

### Issues Found:
{NULL_CHECK_ISSUES}

**Total Issues:** {NULL_CHECK_COUNT}
**Critical:** {NULL_CHECK_CRITICAL}

---

## 4. Exception Handling

### Analysis Results:

| Location | Exception Type | Handled? | Logged? | Issue |
|----------|---------------|----------|---------|-------|
{EXCEPTION_TABLE}

### Issues Found:
{EXCEPTION_ISSUES}

**Total Issues:** {EXCEPTION_COUNT}

---

## 5. Logging

### Analysis Results:

| Location | Log Level | Message Quality | Contains PII? | Issue |
|----------|-----------|-----------------|---------------|-------|
{LOGGING_TABLE}

### Issues Found:
{LOGGING_ISSUES}

**Total Issues:** {LOGGING_COUNT}

---

## 6. Security Analysis

### OWASP Top 10 Check:

| Category | Status | Issues Found | Severity |
|----------|--------|--------------|----------|
{OWASP_TABLE}

### Critical Security Issues:
{SECURITY_ISSUES}

**Security Score:** {SECURITY_SCORE}/10
**Critical Issues:** {SECURITY_CRITICAL_COUNT}

---

## 7. Performance Analysis

### Complexity Analysis:

| Method | Time Complexity | Space Complexity | Issue |
|--------|----------------|------------------|-------|
{PERFORMANCE_TABLE}

### Performance Issues:
{PERFORMANCE_ISSUES}

**Performance Score:** {PERFORMANCE_SCORE}/10
**Critical Issues:** {PERFORMANCE_CRITICAL_COUNT}

---

## 8. JUnit Test Coverage

### Coverage Metrics:

| Metric | Current | Target | Status |
|--------|---------|--------|--------|
| Line Coverage | {LINE_COV}% | 80% | {LINE_STATUS} |
| Branch Coverage | {BRANCH_COV}% | 75% | {BRANCH_STATUS} |
| Method Coverage | {METHOD_COV}% | 90% | {METHOD_STATUS} |

### Test Analysis:
{TEST_ANALYSIS}

**Test Coverage Score:** {TEST_SCORE}/10

---

## 9. Code-Level Evidence

{CODE_EVIDENCE}

---

## 10. Possible Solutions

### Priority 1: Critical (Must Fix Before Merge)
{CRITICAL_SOLUTIONS}

### Priority 2: High (Should Fix)
{HIGH_SOLUTIONS}

### Priority 3: Medium (Nice to Have)
{MEDIUM_SOLUTIONS}

---

## 11. Final Verdict

### Summary:

| Category | Score | Status |
|----------|-------|--------|
| Code Quality | {QUALITY_SCORE}/10 | {QUALITY_STATUS} |
| Security | {SECURITY_SCORE}/10 | {SECURITY_STATUS} |
| Performance | {PERFORMANCE_SCORE}/10 | {PERFORMANCE_STATUS} |
| Test Coverage | {TEST_SCORE}/10 | {TEST_STATUS} |
| **Overall** | **{OVERALL_SCORE}/10** | **{OVERALL_STATUS}** |

### Decision Matrix:

| Criteria | Status | Blocker? |
|----------|--------|----------|
{DECISION_MATRIX}

### **Final Verdict:**

# {VERDICT_EMOJI} **{VERDICT}**

**Reasoning:**
{VERDICT_REASONING}

**Blockers:**
{BLOCKERS}

**Recommendations:**
{RECOMMENDATIONS}

**Estimated Fix Time:** {FIX_TIME}

**Next Steps:**
{NEXT_STEPS}

---

## Impacted Method Analysis

> **Mandatory for every PR review. Posted as a separate GitHub comment, together with the impacted-method regression simulation below.**

### Impacted Methods Table

| Changed method (has diff) | Change type | Direct callers | Transitive callers / entry point | Risk (H/M/L) | Why |
|---|---|---|---|---|---|
| {METHOD_1} | {CHANGE_TYPE_1} | {DIRECT_CALLERS_1} | {TRANSITIVE_CALLERS_1} | {RISK_1} | {WHY_1} |
| {METHOD_2} | {CHANGE_TYPE_2} | {DIRECT_CALLERS_2} | {TRANSITIVE_CALLERS_2} | {RISK_2} | {WHY_2} |

### Impact Classification

| Changed method | Classification | Caller | Caller impact (BREAKS / AT RISK / UNAFFECTED) | Reason |
|---|---|---|---|---|
| {METHOD_1} | {CONTRACT / BEHAVIOR / ORDERING-TIMING / NEW INPUTS} | {CALLER_1} | {CALLER_IMPACT_1} | {CALLER_REASON_1} |

### Not Resolvable Statically

{UNRESOLVED_CALLERS}

---

## Regression Simulation - Impacted Methods

> **Mandatory. Every H/M row in the Impacted Methods Table must be covered by at least one scenario.**

### Scenario - {IMPACTED_SCENARIO_NAME} ({METHOD_1} via {CALLER_1})

**Inputs:**
| Variable | Value |
|---|---|
| {VAR_1} | `{VAL_1}` |

**Before (main):**
```
Caller: {CALLER_1} ({FILE}:{LINE})
Line {N}: {variable} = {expression}
           {variable} = {resolved_value}   [reason]
Result: {BEFORE_OUTCOME}
```

**After (this PR):**
```
Caller: {CALLER_1} ({FILE}:{LINE})
Line {N}: {variable} = {expression}
           {variable} = {resolved_value}   [reason]
Result: {AFTER_OUTCOME}
```

### Summary Table

| Changed method | Caller / entry point | Scenario | Before PR | After PR |
|---|---|---|---|---|
| {METHOD_1} | {CALLER_1} | {IMPACTED_SCENARIO_NAME} | {BEFORE_IMPACTED} | {AFTER_IMPACTED} |

### Untraced Risks (Require Live Runtime)

{IMPACTED_UNTRACED_RISKS}

---


## 12. Regression Simulation - Dry Run

> **Mandatory for every PR review. Posted as a separate GitHub comment.**

### Scenario A - {SCENARIO_A_NAME}

**Inputs:**
| Variable | Value |
|---|---|
| {VAR_1} | `{VAL_1}` |
| {VAR_2} | `{VAL_2}` |

**Before (main - broken path):**
```
Line {N}: {variable} = {expression}
           {variable} = {resolved_value}   [reason]
...
Result: {BEFORE_OUTCOME}
```

**After (this PR - fixed path):**
```
Line {N}: {variable} = {expression}
           {variable} = {resolved_value}   [reason]
...
Result: {AFTER_OUTCOME}
```

---

### Scenario B - {SCENARIO_B_NAME} (Regression Check)

**Inputs:** {REGRESSION_INPUTS}

**Before & After:**
```
{REGRESSION_TRACE}
```

Result: No regression - behaviour unchanged.

---

### Scenario C - {SCENARIO_C_NAME} (Edge/Boundary Case)

{EDGE_CASE_TRACE}

---

### Summary Table

| Scenario | Before PR | After PR |
|---|---|---|
| {SCENARIO_A_NAME} | {BEFORE_A} | {AFTER_A} |
| {SCENARIO_B_NAME} | {BEFORE_B} | {AFTER_B} |
| {SCENARIO_C_NAME} | {BEFORE_C} | {AFTER_C} |

### Untraced Risks (Require Live Runtime)

{UNTRACED_RISKS}

---

## Metrics Summary

- **Total Issues:** {TOTAL_ISSUES}
  - Critical: {CRITICAL_COUNT}
  - High: {HIGH_COUNT}
  - Medium: {MEDIUM_COUNT}
  - Low: {LOW_COUNT}

- **Code Changes:**
  - Files: {FILE_COUNT}
  - Lines Added: {ADDITIONS}
  - Lines Deleted: {DELETIONS}

- **Review Time:** {REVIEW_TIME} minutes
- **Estimated Fix Time:** {FIX_TIME}

---

## References

- PR Link: {PR_URL}
- Related Issues: {RELATED_ISSUES}
- Documentation: {DOCS}

---

**Review completed by:** {REVIEWER}
**Date:** {DATE}
**All issues documented in Bob findings panel**
