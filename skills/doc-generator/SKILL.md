# Documentation Generator

A skill for generating clear, maintainable documentation from code. Produces docs that stay useful over time by focusing on the right level of detail.

## When to Use

- Documenting a new module, library, or API
- Creating onboarding docs for a codebase
- Generating a changelog or migration guide
- Writing inline documentation for complex logic

## Documentation Types

### 1. API Reference

Auto-generated from code, covers every public interface:

- Function signatures with parameter types and return types
- Description of what each function does
- Usage examples for each function
- Error conditions and thrown exceptions

### 2. Guide / Tutorial

Hand-written narrative that teaches concepts:

- Step-by-step instructions for common tasks
- Conceptual explanations of how components interact
- Diagrams showing data flow or architecture
- Prerequisites and setup instructions

### 3. README

The entry point for any project or module:

- What the project does (one paragraph)
- Quick start (get running in under 2 minutes)
- Installation instructions
- Basic usage example
- Link to full documentation

### 4. Changelog

Track what changed between versions:

- Group changes by version number
- Categorize: Added, Changed, Deprecated, Removed, Fixed, Security
- Link to relevant issues or PRs
- Note breaking changes prominently

## Generation Process

### Step 1: Analyze the Code

Read the source files and identify:

1. Public exports (functions, classes, types, constants)
2. Dependencies and integrations
3. Configuration options
4. Error handling patterns
5. Side effects (file I/O, network calls, state mutations)

### Step 2: Extract Documentation Targets

For each public export, gather:

- Name and type signature
- Purpose (from function name, JSDoc, or implementation)
- Parameters with types and constraints
- Return value and its meaning
- Thrown errors or failure modes
- Related functions or types

### Step 3: Generate Documentation

Write documentation following these principles:

#### What to Document

- **Public API**: Every exported function, class, type, and constant
- **Configuration**: All options with defaults and valid values
- **Side effects**: Any state changes, I/O, or external calls
- **Gotchas**: Non-obvious behavior, common mistakes, limitations

#### What NOT to Document

- **Implementation details** that may change (private methods, internal state)
- **Obvious code**: Do not restate what the code already says clearly
- **Unstable internals**: Documenting them creates false expectations

#### Writing Style

- Use active voice ("Returns the user" not "The user is returned")
- Start function descriptions with a verb ("Calculates...", "Validates...")
- Keep sentences short and direct
- Use code examples liberally; show, do not just tell
- Write for someone who has never seen the codebase

### Step 4: Add Examples

For each function, provide at least one example:

```
## filterByStatus(items, status)

Returns items matching the given status.

**Parameters:**
- `items` (Item[]): Array of items to filter
- `status` (string): Status to filter by ("active", "archived", "draft")

**Returns:** Item[] - Filtered array (empty array if no matches)

**Example:**
\`\`\`typescript
const activeItems = filterByStatus(items, "active");
// => [{ id: 1, name: "Widget", status: "active" }]

const noMatch = filterByStatus(items, "deleted");
// => []
\`\`\`
```

### Step 5: Review and Validate

Check the generated documentation:

- [ ] All public exports are documented
- [ ] Examples are correct and runnable
- [ ] No internal implementation details exposed
- [ ] Links and references are valid
- [ ] Formatting is consistent throughout
- [ ] No outdated information from previous versions

## README Template

```markdown
# Project Name

One-line description of what this project does.

## Quick Start

\`\`\`bash
npm install project-name
\`\`\`

\`\`\`typescript
import { mainFunction } from "project-name";

const result = mainFunction({ option: "value" });
console.log(result);
\`\`\`

## Features

- Feature one: brief description
- Feature two: brief description

## Installation

\`\`\`bash
npm install project-name
\`\`\`

## Usage

### Basic Usage

[Show the most common use case]

### Advanced Usage

[Show configuration options and less common patterns]

## API Reference

[Link to full API docs or inline reference]

## Contributing

[How to set up the development environment and submit changes]

## License

[License type]
```

## Changelog Template

```markdown
# Changelog

## [1.2.0] - 2025-03-15

### Added
- New `filterByDate` function for date-range queries

### Changed
- `search` now returns paginated results by default

### Fixed
- Race condition in concurrent cache updates

### Breaking Changes
- `search` response format changed from array to paginated object
```

## Tips

- Documentation is a product; treat it with the same care as code
- Write docs when the code is fresh in your mind, not weeks later
- If a function needs a long explanation, it may need a simpler design
- Keep examples minimal but complete (runnable without extra setup)
- Review docs when you review code; they should evolve together
