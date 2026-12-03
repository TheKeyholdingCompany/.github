<!-- Use the same format as commit messages: `<type>: <description>`. Keep it under 72 characters. -->

Closes XYZ-0000 <!-- Use the coral reference here. -->

# Description
The body must mention the work item code at the top of the PR.

# Why
Explain the **problem** this PR solves, not the solution.

Write enough that a reviewer who hasn't been following the work understands what was broken, slow, risky, or missing — and why it matters.

# What
Describe the **solution**: what approach was taken and why. For non-trivial changes, explain the key design decisions and trade-offs.

If the implementation has multiple phases or components, describe how they fit together.

# Changes

A concise bullet list of the main files or components changed. Omit for small PRs where the diff is self-explanatory.

# Test plan
A checklist of how to verify this PR is correct.

Add manual smoke test steps for any behaviour that automated tests don't cover.

# Bug cause
<!-- Bug fixes only. Delete this section for any other PR. -->
- **What caused it:** <!-- one sentence -->
- **What change introduced it:** <!-- work item code, PR number, or "Don't know" -->
- **Why our checks missed it:** <!-- one sentence, or "Don't know" -->
