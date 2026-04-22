<!--
TAD Template - Markdown Format
==============================
This is the standard Technical Architecture Document template in markdown format.
Use this as the base for creating TAD pages via the confluence CLI.

Usage:
- Replace placeholder values in [brackets]
- Write to /tmp/tad-<slug>.md
- Create with: confluence create-child "TAD: Title" 3025403960 --format markdown --file /tmp/tad-<slug>.md
-->

| | |
|---|---|
| **Author** | @AuthorTag |
| **Domain** | [Domain/Team] |
| **Date** | [YYYY-MM-DD] |

# Summary

[One paragraph explanation of the service or feature.]

# Motivation

[Why are we doing this? What use cases does it support? What is the expected outcome?]

# Detailed Design

This is the technical portion (bulk) of the TAD. Explain the design in sufficient detail that:

- Its interaction with other services and features is clear.
- It is reasonably clear how the service would be implemented.
- Corner cases are dissected by example.
- Any new terminology should be defined here.
- Visually help articulating the solution or challenges (Diagrams, Flow Charts).

# Drawbacks

[What would happen if we did *not* do this?]

# Rationale & Alternatives

[What other designs have been considered and what is the rationale for not choosing them?]

# Prior Research

[Are there any published papers or great posts that discuss this? If you have some relevant papers to refer to, this can serve as a more detailed theoretical background.]

# Unresolved Questions

- [What parts of the design do you expect to resolve through the TAD process before this gets merged?]
- [What parts of the design do you expect to resolve through the implementation of this feature before stabilization?]
