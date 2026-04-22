<!--
JIRA Issue Template
===================
This template defines the structure for JIRA ticket descriptions created via the jira-create skill.

All tickets follow the **3Cs format** adapted for engineering execution:

| Section | Purpose | Key Question |
|---------|---------|--------------|
| **Context** | Why are we doing this? | What's the background and motivation? |
| **Contract** | What needs to be done? | What's the scope, approach, and boundaries? |
| **Confirmation** | How do we know it's done? | What are the acceptance criteria? |

Instructions:
- Fill in each section based on the information gathered from the user
- Use checkboxes for confirmation/acceptance criteria items (task list in ADF)
- Omit sub-sections that are not applicable
- Keep links in Context if user provides reference materials

IMPORTANT - Formatting for JIRA Cloud:
- JIRA Cloud requires Atlassian Document Format (ADF) JSON for rich formatting
- Plain markdown will display as raw text
- For CLI usage, convert this template to ADF JSON using adf_template.json as reference
- See adf_reference.md for ADF node types and syntax
-->

## Context

[Why this task exists. Background, motivation, and relevant links. Reference to epic, related tickets, or technical decisions that led here.]

Related epic: [epic_key]

## Contract

**Deliverables:**
- [Specific thing to build/change #1]
- [Specific thing to build/change #2]

**Technical Approach:**
[Brief description of how to implement, key files/components involved. Sample code, suggested design patterns etc.]

**Out of Scope:**
- [Explicit boundaries to prevent scope creep]

## Confirmation

- [ ] [Specific, measurable criterion #1]
- [ ] [Specific, measurable criterion #2]
- [ ] [Specific, measurable criterion #3]
- [ ] Code reviewed and approved
- [ ] Tests written/updated
