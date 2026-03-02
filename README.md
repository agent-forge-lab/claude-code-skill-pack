# Claude Code Skill Pack by Agent Forge

A collection of 6 practical, production-ready skills for Claude Code. Each skill provides a structured workflow that you can invoke directly in your Claude Code sessions to boost your development productivity.

## What's Included

| Skill | Description |
|-------|-------------|
| [tdd-workflow](skills/tdd-workflow/SKILL.md) | Guided Red-Green-Refactor cycle for test-driven development |
| [code-review](skills/code-review/SKILL.md) | Systematic code review with security, performance, and correctness checklists |
| [smart-commit](skills/smart-commit/SKILL.md) | Generate clear commit messages that capture the "why" behind changes |
| [debug-detective](skills/debug-detective/SKILL.md) | Structured bug investigation process: reproduce, hypothesize, verify, fix |
| [api-builder](skills/api-builder/SKILL.md) | Design and build REST API endpoints with consistent patterns |
| [doc-generator](skills/doc-generator/SKILL.md) | Generate clear, maintainable documentation from code |

## Installation

### Option 1: Copy Individual Skills

1. Choose the skills you want from the `skills/` directory
2. Copy the skill folder into your project's `.claude/skills/` directory:

```bash
# Example: install the tdd-workflow skill
mkdir -p .claude/skills
cp -r skills/tdd-workflow .claude/skills/
```

3. The skill is now available in your Claude Code sessions

### Option 2: Install All Skills

Copy the entire skills collection:

```bash
mkdir -p .claude/skills
cp -r skills/* .claude/skills/
```

### Option 3: Global Installation

Install skills globally so they are available in all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

## Usage

Once installed, you can reference a skill in your Claude Code conversation. For example:

- "Use the tdd-workflow skill to implement this feature"
- "Review this PR using the code-review skill"
- "Help me debug this issue using the debug-detective approach"
- "Generate documentation for this module using doc-generator"

Each skill provides a step-by-step workflow that Claude Code follows to complete the task systematically.

## Skill Details

### TDD Workflow
Guides you through the complete Red-Green-Refactor cycle. Start with a failing test, write minimal code to pass, then refactor with confidence. Includes an edge case checklist and test organization guidelines.

### Code Review
A comprehensive review process covering correctness, security, performance, readability, testing, and dependencies. Includes comment templates for bugs, security issues, and suggestions.

### Smart Commit
Generates commit messages following the Conventional Commits format with a focus on explaining WHY changes were made. Includes good and bad examples for reference.

### Debug Detective
A systematic investigation process: reproduce the bug, gather evidence, form hypotheses, test them one at a time, and fix with verification. Includes a catalog of common bug patterns.

### API Builder
Design REST APIs from resource definition through endpoint implementation. Covers request/response schemas, pagination, filtering, error handling, and a full implementation checklist.

### Documentation Generator
Create API references, guides, READMEs, and changelogs from code. Includes templates, writing style guidelines, and a review checklist.

## Requirements

- Claude Code (any version that supports custom skills)
- No additional dependencies required

## License

MIT License. See individual skill files for details.

---

Built by Agent Forge
