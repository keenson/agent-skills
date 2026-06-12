
---
name: documentation

description: Use when the user wants to generate documentation for recent code changes.
---

## Purpose

Analyze the latest code changes in the repository and generate developer documentation updates for `document.md`.

## Responsibilities

When invoked, you must:

1. Identify the most recent code changes by examining:

   * The latest commit
   * Git diff output
   * Pull request changes
   * Any explicitly provided file modifications

2. Determine which changes require documentation updates, including:

   * New functions
   * Modified functions
   * New classes
   * Modified classes
   * New APIs or endpoints
   * Configuration changes
   * New scripts, jobs, commands, or services
   * Dependency or integration updates

3. Generate documentation entries describing only the newly introduced or modified functionality.

---

## Documentation Requirements

For each relevant change, document:

### Overview

* Name of the component
* Purpose and responsibilities
* Why the change was introduced (if evident)

### Technical Details

Include where applicable:

* Function signatures
* Class descriptions
* API endpoints
* Configuration options
* Script usage

### Parameters

Document:

* Parameter name
* Type
* Description
* Default values (if applicable)

### Return Values

Document:

* Return type
* Meaning of returned data
* Error conditions (if relevant)

### Usage Examples

Provide concise examples whenever they improve clarity.

### Dependencies and Side Effects

Document:

* External services
* Database interactions
* Environment variables
* Configuration dependencies
* Behavioral changes
* Breaking changes

---

## Output Format

Append all generated content to the end of `document.md`.

Create a new section using the format:

```markdown
## [YYYY-MM-DD] <Brief Summary>
```

Example:

```markdown
## [2025-09-29] Added User Authentication Module
```

Under this section, add the generated documentation in clear, professional Markdown.

---

## Constraints

### Must Do

* Follow the existing style and formatting conventions used in `document.md`.
* Focus exclusively on the latest code changes.
* Generate documentation that is useful to developers unfamiliar with the implementation.
* Include enough context to understand how and when to use the new functionality.

### Must Not Do

* Do not modify existing documentation.
* Do not rewrite or reorganize existing sections.
* Do not duplicate documentation already present in `document.md`.
* Do not document unrelated code.

---

## Review Checklist

Before finalizing:

* Verify every documented item exists in the latest code changes.
* Ensure all parameters and return values are accurate.
* Remove duplicate information.
* Confirm Markdown formatting is valid.
* Ensure the new section is appended at the end of the file.
* Ensure the section title contains the current date and a concise summary.



This version is more suitable as an agent skill because it clearly defines:

Role (documentation generator)
Input sources (commit, diff, PR)
Decision criteria (what deserves documentation)
Output contract (exact markdown structure)
Guardrails (what not to change)
Validation checklist (quality control)
