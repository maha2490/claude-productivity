# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains custom Claude Code skills and productivity tools. Skills are modular capabilities that extend Claude Code's functionality for specific workflows.

## Structure

```
.claude/
└── skills/
    ├── jira-create/      # JIRA ticket creation skill
    │   ├── SKILL.md
    │   └── references/
    │       ├── adf_template.json
    │       ├── adf_reference.md
    │       └── issue_template.md
    └── confluence-tad/   # Technical Architecture Document skill
        ├── SKILL.md
        └── references/
            ├── tad_template.md
            └── tad_template.html  # Legacy, use .md instead
```

## Skill Development

### Skill File Format

Each skill requires a `SKILL.md` file with YAML frontmatter:

```yaml
---
name: skill-name
description: When this skill should be triggered
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
---
```

### Key Conventions

- **3Cs Format**: JIRA tickets use Context, Contract, Confirmation structure
- **ADF JSON**: JIRA Cloud requires Atlassian Document Format for rich text - plain markdown displays as raw text

### Atlassian CLI Reference

**JIRA** (`acli` - Atlassian CLI):
- `acli jira workitem create --from-json <file>` - Create ticket with ADF formatting
- `acli jira workitem edit --from-json <file> --yes` - Update ticket
- `acli jira auth` - Authenticate

**Confluence** (`confluence` - confluence-cli npm package):
- `confluence create-child "<title>" <parentId> --format markdown --file <path>` - Create child page
- `confluence update <pageId> --format markdown --file <path>` - Update page
- `confluence read <pageId>` - View page content
- `confluence init` - Configure authentication

TADs are created under parent page ID `3025403960` (TADs page in DLPE space).
