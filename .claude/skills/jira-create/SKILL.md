---
name: jira-create
description: This skill should be used when creating new JIRA tickets, when the user wants to file a bug report, story, or task in JIRA, or when interactively building a well-structured ticket.
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
---

# JIRA Create Skill

## Overview

Create well-structured JIRA tickets using the Atlassian MCP Server or Atlassian CLI (`acli`), guiding users through gathering required information and formatting descriptions using a consistent template.

**Note: Prefer using the Atlassian MCP Server tools when available. The MCP server provides direct API integration without requiring CLI installation.**

## When to Use

Use this skill when:
- Creating a new JIRA ticket (Story, Bug, Task, Epic)
- User explicitly requests "create ticket", "file bug", "add story", etc.
- Building a structured ticket description interactively

Do NOT use this skill for:
- Searching existing tickets (use `jira-search` instead)
- Updating existing tickets (use `jira-update` instead)
- Sprint planning or backlog analysis (use `jira-backlog-summary` instead)

## Quick Reference

### MCP Server (Preferred)

**Create Issue:**
```
mcp__plugin_patsy_atlassian__createJiraIssue
  cloudId: "your-cloud-id"
  projectKey: "KEY"
  issueTypeName: "Story"
  summary: "Ticket summary"
  description: "Description text"
  assignee_account_id: "user-id" (optional)
  additional_fields: {
    labels: ["bug", "urgent"],
    priority: { name: "High" }
  }
```

### CLI Fallback

**IMPORTANT:** JIRA Cloud requires **Atlassian Document Format (ADF)** JSON for rich text formatting. Plain markdown or wiki markup will display as raw text.

**Basic Create (plain text only):**
```bash
acli jira workitem create \
  --project "KEY" \
  --type "Story" \
  --summary "Ticket summary" \
  --description "Plain text description (no formatting)"
```

**With Rich Formatting (requires ADF JSON):**
```bash
# Create ticket from ADF JSON file
acli jira workitem create --from-json "/tmp/ticket.json"

# Edit existing ticket with ADF JSON
acli jira workitem edit --from-json "/tmp/ticket-update.json" --yes
```

See `references/adf_template.json` for the ADF JSON structure.

## Step-by-Step Process

### 1. Check for MCP Server Availability

First, check if the Atlassian MCP Server is available by looking for these tools:
- `mcp__plugin_patsy_atlassian__createJiraIssue` - Create new issues
- `mcp__plugin_patsy_atlassian__getJiraIssue` - Get issue details (for validation)
- `mcp__plugin_patsy_atlassian__getAccessibleAtlassianResources` - Get cloud ID

If MCP tools are available, prefer using them over the CLI approach.

### 2. Read the Issue Template

Read `references/issue_template.md` in this skill directory to understand the expected ticket structure.

### 3. Gather Required Information

Collect from user:
- **Project key** (e.g., "PROJ", "ENG", "PLAT")
- **Issue type** (Story, Bug, Task, Epic)
- **Summary** (concise, action-oriented title)

### 4. Gather Description Components (3Cs Format)

All engineering tickets follow the **3Cs format**:

| Section | Purpose | Key Question |
|---------|---------|--------------|
| **Context** | Why are we doing this? | What's the background and motivation? |
| **Contract** | What needs to be done? | What's the scope, approach, and boundaries? |
| **Confirmation** | How do we know it's done? | What are the acceptance criteria? |

**For Stories/Tasks:**
- Context: Why this task exists, background, motivation, links to epic/related tickets
- Contract: Deliverables, technical approach, out of scope boundaries
- Confirmation: Specific, measurable acceptance criteria as checkboxes

**For Bugs:**
- Context: What's broken, impact, environment details
- Contract: Steps to reproduce, expected vs actual behavior
- Confirmation: Criteria for verifying the fix works

### 5. Gather Optional Information

Ask if user wants to specify:
- Assignee (email or "@me" for self-assign)
- Priority (Highest, High, Medium, Low, Lowest)
- Labels (comma-separated)
- Epic link (parent epic key)
- Components (comma-separated)
- Story points (for Stories)

### 6. Format Description

Build description using the 3Cs template structure:
- Use Context, Contract, Confirmation sections
- Include only sub-sections with content
- Format confirmation items as checkboxes (task list)
- Include "Code reviewed and approved" and "Tests written/updated" in Confirmation when applicable

**For CLI:** Generate ADF JSON using `references/adf_template.json` as a base. ADF is required for:
- Headings (h2 for section titles)
- Bold text
- Bullet lists and nested lists
- Code formatting (inline and blocks)
- Clickable links
- Task list checkboxes

### 7. Validate Input

- Project key: uppercase alphanumeric (e.g., "PROJ")
- Summary: < 255 characters
- Epic link format: KEY-123
- Labels: no spaces in individual labels

### 8. Show Preview and Confirm

Display the formatted description and operation before execution (whether using MCP or CLI).

### 9. Execute Operation

Use the appropriate MCP tool or CLI command based on availability.

**MCP Example:**
```
mcp__plugin_patsy_atlassian__createJiraIssue with:
  cloudId: "your-cloud-id"
  projectKey: "PROJ"
  issueTypeName: "Story"
  summary: "Add user authentication system"
  description: "[formatted markdown description]"
  assignee_account_id: "user-id"
  additional_fields: {
    labels: ["security", "backend"]
  }
```

**CLI Example (with ADF JSON):**
```bash
# 1. Generate ADF JSON file (see references/adf_template.json)
# 2. Create ticket from JSON
acli jira workitem create --from-json "/tmp/ticket.json"
```

**IMPORTANT:** For rich formatting with CLI, you must use `--from-json` with ADF JSON. The `--description-file` flag treats content as plain text.

### 10. Provide Summary

Show created ticket key and link: `https://your-domain.atlassian.net/browse/PROJ-123`

## Description Templates (3Cs Format)

### Story/Task Template
```markdown
## Context

[Why this task exists. Background, motivation, and relevant links. Reference to epic, related tickets, or technical decisions that led here.]

Related epic: [epic_key]

## Contract

**Deliverables:**
- [Specific thing to build/change #1]
- [Specific thing to build/change #2]

**Technical Approach:**
[Brief description of how to implement, key files/components involved]

**Out of Scope:**
- [Explicit boundaries to prevent scope creep]

## Confirmation

- [ ] [Specific, measurable criterion #1]
- [ ] [Specific, measurable criterion #2]
- [ ] [Specific, measurable criterion #3]
- [ ] Code reviewed and approved
- [ ] Tests written/updated
```

### Bug Template
```markdown
## Context

[What's broken and the impact on users/system]

Related epic: [epic_key]
Environment: [production/staging/local]
Browser/Platform: [if applicable]

## Contract

**Steps to Reproduce:**
1. [Step one]
2. [Step two]
3. [Step three]

**Expected Behavior:**
[What should happen]

**Actual Behavior:**
[What actually happens]

**Out of Scope:**
- [What this fix will NOT address]

## Confirmation

- [ ] Bug no longer reproducible following steps above
- [ ] Expected behavior now occurs
- [ ] No regression in related functionality
- [ ] Code reviewed and approved
- [ ] Tests written/updated
```

## Common Mistakes

| Mistake | Solution |
|---------|----------|
| Using markdown/wiki markup with CLI | JIRA Cloud requires ADF JSON for formatting. Use `--from-json` with ADF JSON file |
| Using `--description-file` for rich text | This flag treats content as plain text. Use `--from-json` instead |
| Spaces in labels | Labels must be comma-separated with no spaces: `--label "label1,label2"` |
| Missing 3Cs structure | Always use Context, Contract, Confirmation sections |
| Vague confirmation criteria | Criteria should be specific and measurable (checkboxes) |
| Omitting optional sub-sections | Skip empty sub-sections entirely, don't include blank placeholders |

## Troubleshooting

- **"Project does not exist"**: Verify project key is correct and user has access
- **"Issue type not found"**: Check available issue types for the project
- **"Field required"**: Some projects require additional fields (components, fix versions)
- **Permission errors**: User may lack permission to create tickets in this project

## Configuration Requirements

Ensure user is authenticated:
```bash
acli jira auth
```

This prompts for:
- Jira URL (e.g., `https://your-domain.atlassian.net`)
- Email address
- API token (create at https://id.atlassian.com/manage-profile/security/api-tokens)

## MCP Server Integration

### Available Tools

The Atlassian MCP Server provides these JIRA creation tools:

- **`mcp__plugin_patsy_atlassian__createJiraIssue`** - Create a new issue
  - Parameters:
    - `cloudId` (string) - Atlassian cloud instance ID or site URL
    - `projectKey` (string) - Project key (e.g., "PROJ")
    - `issueTypeName` (string) - Issue type (Story, Bug, Task, Epic)
    - `summary` (string) - Issue title
    - `description` (string) - Issue description (supports markdown)
    - `assignee_account_id` (string, optional) - User account ID for assignee
    - `additional_fields` (object, optional) - Additional fields like labels, priority, components
  - Returns: Created issue details with key and link

- **`mcp__plugin_patsy_atlassian__getJiraIssue`** - Get issue details
  - Parameters: `cloudId` (string), `issueIdOrKey` (string)
  - Returns: Full issue details
  - Use this to validate the project exists or check created ticket

- **`mcp__plugin_patsy_atlassian__getAccessibleAtlassianResources`** - Get cloud ID
  - Parameters: None
  - Returns: List of accessible Atlassian resources with cloud IDs
  - Use this to discover the cloud ID for your Atlassian instance

### MCP vs CLI Usage

**Use MCP Server when:**
- Available in the environment
- Need structured responses with issue key
- Want consistent error handling
- Prefer direct API integration

**Use CLI when:**
- MCP server is not configured
- Need interactive prompts for fields
- Working with custom acli configurations
- Using description files for complex formatting

### Example MCP Workflow

**Create a story with full details (3Cs format):**
```
1. Get cloud ID (if not already known):
   Use mcp__plugin_patsy_atlassian__getAccessibleAtlassianResources

2. Create the issue:
   Use mcp__plugin_patsy_atlassian__createJiraIssue with:
   cloudId: "your-cloud-id-or-site-url"
   projectKey: "PROJ"
   issueTypeName: "Story"
   summary: "Implement user authentication"
   description: "## Context\n\nUsers need secure authentication to access protected resources.\n\nRelated epic: PROJ-100\n\n## Contract\n\n**Deliverables:**\n- POST /api/auth/login endpoint\n- JWT token generation\n\n**Technical Approach:**\nUse bcrypt for password hashing, JWT for tokens.\n\n**Out of Scope:**\n- OAuth/social login\n\n## Confirmation\n\n- [ ] Login returns valid JWT for correct credentials\n- [ ] Login returns 401 for invalid credentials\n- [ ] Code reviewed and approved\n- [ ] Tests written/updated"
   assignee_account_id: "user-id"
   additional_fields: {
     labels: ["security", "backend"],
     priority: { name: "High" }
   }

3. MCP returns issue key (e.g., "PROJ-123") and link
```
