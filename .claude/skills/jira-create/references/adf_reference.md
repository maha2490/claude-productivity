# Atlassian Document Format (ADF) Quick Reference

JIRA Cloud requires ADF JSON for rich text formatting. This reference covers the common node types used in ticket descriptions.

## Document Structure

Every ADF document has this wrapper:
```json
{
  "type": "doc",
  "version": 1,
  "content": [ /* array of block nodes */ ]
}
```

## Block Nodes

### Heading
```json
{
  "type": "heading",
  "attrs": { "level": 2 },
  "content": [{ "type": "text", "text": "Heading Text" }]
}
```
Levels: 1-6 (use level 2 for 3Cs section headings)

### Paragraph
```json
{
  "type": "paragraph",
  "content": [{ "type": "text", "text": "Paragraph text" }]
}
```

### Bullet List
```json
{
  "type": "bulletList",
  "content": [
    {
      "type": "listItem",
      "content": [{
        "type": "paragraph",
        "content": [{ "type": "text", "text": "Item 1" }]
      }]
    },
    {
      "type": "listItem",
      "content": [{
        "type": "paragraph",
        "content": [{ "type": "text", "text": "Item 2" }]
      }]
    }
  ]
}
```

### Nested Bullet List
```json
{
  "type": "listItem",
  "content": [
    {
      "type": "paragraph",
      "content": [{ "type": "text", "text": "Parent item:" }]
    },
    {
      "type": "bulletList",
      "content": [
        { "type": "listItem", "content": [{ "type": "paragraph", "content": [{ "type": "text", "text": "Nested item" }] }] }
      ]
    }
  ]
}
```

### Ordered List
```json
{
  "type": "orderedList",
  "content": [
    { "type": "listItem", "content": [{ "type": "paragraph", "content": [{ "type": "text", "text": "Step 1" }] }] },
    { "type": "listItem", "content": [{ "type": "paragraph", "content": [{ "type": "text", "text": "Step 2" }] }] }
  ]
}
```

### Task List (Checkboxes)
```json
{
  "type": "taskList",
  "attrs": { "localId": "unique-list-id" },
  "content": [
    {
      "type": "taskItem",
      "attrs": { "localId": "task-1", "state": "TODO" },
      "content": [{ "type": "text", "text": "Task description" }]
    }
  ]
}
```
State values: `TODO`, `DONE`

### Code Block
```json
{
  "type": "codeBlock",
  "attrs": { "language": "typescript" },
  "content": [{ "type": "text", "text": "const x = 1;" }]
}
```
Common languages: `typescript`, `javascript`, `python`, `bash`, `json`

## Inline Marks

Marks are applied to text nodes to add formatting.

### Bold
```json
{ "type": "text", "text": "bold text", "marks": [{ "type": "strong" }] }
```

### Italic
```json
{ "type": "text", "text": "italic text", "marks": [{ "type": "em" }] }
```

### Inline Code
```json
{ "type": "text", "text": "code", "marks": [{ "type": "code" }] }
```

### Link
```json
{
  "type": "text",
  "text": "link text",
  "marks": [{
    "type": "link",
    "attrs": { "href": "https://example.com" }
  }]
}
```

### Combined Marks
```json
{
  "type": "text",
  "text": "bold and italic",
  "marks": [{ "type": "strong" }, { "type": "em" }]
}
```

## Full Ticket JSON Structure

For creating tickets with `acli jira workitem create --from-json`:

```json
{
  "project": "PROJECT_KEY",
  "type": "Task",
  "summary": "Ticket title",
  "parent": "EPIC-123",
  "labelsToAdd": ["label1", "label2"],
  "description": {
    "type": "doc",
    "version": 1,
    "content": [ /* ADF nodes */ ]
  }
}
```

For editing tickets with `acli jira workitem edit --from-json`:

```json
{
  "issues": ["PROJ-123"],
  "description": {
    "type": "doc",
    "version": 1,
    "content": [ /* ADF nodes */ ]
  }
}
```

## 3Cs Template Structure

For engineering tickets, use this ADF structure:

1. **Context** (h2 heading)
   - Paragraph(s) explaining why
   - Link to related tickets

2. **Contract** (h2 heading)
   - Bold "Deliverables:" + bullet list
   - Bold "Technical Approach:" + paragraph or code block
   - Bold "Out of Scope:" + bullet list

3. **Confirmation** (h2 heading)
   - Task list with checkboxes
   - Always include: "Code reviewed and approved", "Tests written/updated"
