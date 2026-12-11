# PR Reviewer & Impact Analyzer Skill for DAM Agents

A comprehensive, production-grade Pull Request review and regression simulation skill designed for DAM (Digital Assistant & Multi-Agent) Code Guardian and Claude Code agents.

## Overview

This skill equips review agents with a structured 12-point review methodology:

1. **Diff Analysis:** File counts, change complexity, detected code patterns.
2. **Impact on Current Code:** Component impact, backward compatibility, breaking changes.
3. **Null Checks:** Tabular null safety inspection with risk levels and required fixes.
4. **Exception Handling:** Exception catching, propagation, and logging analysis.
5. **Logging Quality:** Log levels, message clarity, PII prevention.
6. **Security Analysis:** OWASP Top 10 vulnerability checks and security scoring.
7. **Performance Analysis:** Time & Space complexity analysis on altered algorithms.
8. **JUnit Test Coverage:** Line, branch, and method coverage verification against targets.
9. **Code-Level Evidence:** Grounded citations with file paths and line numbers.
10. **Possible Solutions:** Prioritized fix recommendations (Critical, High, Medium).
11. **Final Verdict:** Aggregated scoring, decision matrix, blockers, and recommendation.
12. **Impacted Method Analysis & Dry Run Simulation:** Full static call hierarchy tracing and scenario-based dry run execution traces.

---

## Repository Structure

- [`SKILL.md`](SKILL.md) - The complete skill definition, frontmatter schema, and review prompt templates.
- [`README.md`](README.md) - Documentation and integration instructions.

---

## Usage in DAM Agents / Code Guardian

To integrate this skill into your DAM Agent:

### 1. In `work/CONFIG.md`
Add the skill to your **Review Skills** table:

```markdown
### Review Skills

| Skill | Source Repository / Path | File Triggers | Output Section Header |
| :--- | :--- | :--- | :--- |
| `pr-reviewer-dam` | `Pooja-Anand-IBM-2/PR-Reviewer-DAM` | `*` | PR Analysis Report |
```

### 2. Prompting in Agent Chat
```text
Review open pull requests using the pr-reviewer-dam skill from Pooja-Anand-IBM-2/PR-Reviewer-DAM.
```
