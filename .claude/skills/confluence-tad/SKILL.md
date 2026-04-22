---
name: confluence-tad
description: This skill should be used when creating Technical Architecture Documents (TADs) in Confluence, when the user wants to write a design doc, RFC, or technical proposal.
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# Confluence TAD Skill

## Overview

Create well-structured Technical Architecture Documents (TADs) in Confluence using the `confluence` CLI, guiding users through gathering required information and formatting content using the org's standard TAD template.

## When to Use

Use this skill when:
- Creating a new Technical Architecture Document (TAD)
- Writing a design doc, RFC, or technical proposal
- User explicitly requests "create TAD", "write design doc", "new RFC", etc.

Do NOT use this skill for:
- Creating JIRA tickets (use `jira-create` instead)
- Creating other Confluence page types (meeting notes, runbooks, etc.)
- Updating existing TADs

## Quick Reference

### CLI Commands

**Create TAD (as child of TADs page):**
```bash
confluence create-child "[TAD] Feature Name" 3025403960 --format markdown --file /tmp/tad-content.md
```

**View existing page:**
```bash
confluence read <page-id>
confluence info <page-id>
```

**Update existing page:**
```bash
confluence update <page-id> --format markdown --file /tmp/tad-content.md
```

## Step-by-Step Process

### 1. Gather Required Information

Collect from user:
- **Title** (format: `[TAD] Feature/Service Name`)
- **Author** (their name or Confluence @mention tag)
- **Domain** (team/area, e.g., "Platform", "Data", "Infrastructure")

**Default location (do not ask unless user specifies otherwise):**
- Parent page: TADs (ID: `3025403960`)
- Space: DLPE
- URL: https://adl-technology.atlassian.net/wiki/spaces/DLPE/pages/3025403960/TADs

### 2. Gather TAD Content

Walk through each section of the TAD template:

| Section | Purpose | Guidance |
|---------|---------|----------|
| **Summary** | One paragraph overview | What is this service/feature in a nutshell? |
| **Motivation** | Why we're doing this | Use cases, expected outcomes, business value |
| **Detailed Design** | Technical implementation | Architecture, interactions, corner cases, diagrams |
| **Drawbacks** | Risks of not doing this | What happens if we don't build it? |
| **Rationale & Alternatives** | Other options considered | Why this approach over others? |
| **Prior Research** | References and background | Papers, posts, existing solutions |
| **Unresolved Questions** | Open items | What needs resolution before/during implementation? |

### 3. Format Content

Write the TAD content to a temporary markdown file at `/tmp/tad-<slug>.md`.

Use the template structure from `references/tad_template.md`. The CLI accepts markdown format and converts it automatically.

**Markdown structure:**
```markdown
| | |
|---|---|
| **Author** | @AuthorTag |
| **Domain** | Team Name |
| **Date** | YYYY-MM-DD |

# Summary
[One paragraph...]

# Motivation
[Why...]

# Detailed Design
[Technical details...]

# Drawbacks
[What if we don't...]

# Rationale & Alternatives
[Other options...]

# Prior Research
[References...]

# Unresolved Questions
[Open items...]
```

### 4. Show Preview and Confirm

Display the formatted TAD sections before creation. Confirm:
- Title is correct
- All sections have appropriate content

### 5. Execute Creation

Create the page as a child of the TADs page:

```bash
confluence create-child "[TAD] Feature Name" 3025403960 --format markdown --file /tmp/tad-content.md
```

The command outputs:
- Page ID
- Page URL
- Confirmation of parent page

### 6. Provide Summary

Show the created page URL to the user:
`https://adl-technology.atlassian.net/wiki/spaces/DLPE/pages/<page-id>`

## TAD Template Structure

```
┌─────────────────────────────────┐
│ Metadata Table                  │
│ ┌─────────┬───────────────────┐ │
│ │ Author  │ @mention          │ │
│ │ Domain  │ [team/area]       │ │
│ │ Date    │ [YYYY-MM-DD]      │ │
│ └─────────┴───────────────────┘ │
├─────────────────────────────────┤
│ Summary                         │
│ One paragraph explanation       │
├─────────────────────────────────┤
│ Motivation                      │
│ Why? Use cases? Expected outcome│
├─────────────────────────────────┤
│ Detailed Design                 │
│ • Service interactions          │
│ • Implementation details        │
│ • Corner cases                  │
│ • Terminology                   │
│ • Diagrams/flowcharts           │
├─────────────────────────────────┤
│ Drawbacks                       │
│ What if we don't do this?       │
├─────────────────────────────────┤
│ Rationale & Alternatives        │
│ Other designs considered        │
├─────────────────────────────────┤
│ Prior Research                  │
│ Papers, posts, references       │
├─────────────────────────────────┤
│ Unresolved Questions            │
│ • Pre-merge questions           │
│ • Pre-stabilization questions   │
└─────────────────────────────────┘
```

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| Vague Summary | Summary should be one clear paragraph, not a list |
| Empty Detailed Design | This is the bulk of the TAD - push for specifics |
| No alternatives considered | Always document why alternatives were rejected |
| Skipping Unresolved Questions | Even "none" is better than omitting the section |
| Wrong parent page ID | Always use `3025403960` for TADs page |

## Troubleshooting

- **"getaddrinfo ENOTFOUND"**: Run `confluence init` to configure the CLI
- **Authentication errors**: Re-run `confluence init -d adl-technology.atlassian.net -a basic -e YOUR_EMAIL`
- **Permission errors**: User may lack permission to create pages in this space

## CLI Reference

The `confluence` CLI (npm package `confluence-cli`) supports full CRUD operations:

```bash
# Create as child page (primary method for TADs)
# Title format: [TAD] Feature Name
confluence create-child "[TAD] Feature Name" <parentId> --format markdown --file <path>

# Create in space root
confluence create "<title>" <spaceKey> --format markdown --file <path>

# Read page content
confluence read <pageId>

# Update existing page
confluence update <pageId> --format markdown --file <path>

# Get page info
confluence info <pageId>

# Search pages
confluence search "<query>"
```

### Configuration

CLI config stored at `~/.confluence-cli/config.json`. Initialize with:

```bash
confluence init -d adl-technology.atlassian.net -a basic -e <email> -t <api-token>
```

Get API token from: https://id.atlassian.com/manage-profile/security/api-tokens
