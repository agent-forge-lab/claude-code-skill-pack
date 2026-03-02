# Smart Commit

A skill for generating clear, informative git commit messages that capture the "why" behind changes, not just the "what."

## When to Use

- Before committing staged changes
- When you want to write a commit message that future maintainers will appreciate
- When working on a team and communication through commits matters

## Commit Message Structure

### Format

```
<type>: <subject>

<body>

<footer>
```

### Types

| Type | When to Use |
|------|------------|
| feat | A new feature or capability |
| fix | A bug fix |
| refactor | Code restructuring without behavior change |
| test | Adding or updating tests |
| docs | Documentation changes |
| perf | Performance improvement |
| chore | Build, CI, dependency updates |
| style | Formatting, whitespace (no logic change) |

### Subject Line Rules

1. Keep it under 50 characters
2. Use imperative mood ("Add feature" not "Added feature")
3. Do not end with a period
4. Describe what the commit does at a high level

### Body Rules

1. Separate from subject with a blank line
2. Wrap at 72 characters
3. Explain WHY the change was made, not WHAT was changed
4. The diff shows what changed; the body explains the motivation
5. Include context that is not obvious from the code

### Footer Rules

1. Reference issue numbers: `Fixes #123`, `Closes #456`
2. Note breaking changes: `BREAKING CHANGE: <description>`
3. Add co-authors if applicable

## Workflow

### Step 1: Review Staged Changes

Before writing the message, understand what you are committing:

```bash
git diff --staged
git status
```

### Step 2: Identify the Purpose

Ask yourself:
- Why was this change necessary?
- What problem does it solve?
- What alternatives were considered?
- Are there any side effects?

### Step 3: Draft the Message

Write the commit message following the structure above.

### Step 4: Verify

Check the message against this checklist:
- [ ] Subject is clear and under 50 characters
- [ ] Type prefix is accurate
- [ ] Body explains WHY (not just WHAT)
- [ ] Related issues are referenced
- [ ] No sensitive information in the message

## Examples

### Good Commit Messages

```
feat: add rate limiting to public API endpoints

Third-party integrations were causing intermittent 503 errors
during peak hours by sending bursts of 500+ requests per second.
A token bucket algorithm (100 req/s per client) provides fair
access without impacting normal usage patterns.

The 429 response includes a Retry-After header so well-behaved
clients can back off gracefully.

Fixes #892
```

```
fix: prevent duplicate webhook deliveries on retry

When a webhook delivery timed out, the retry logic was not checking
whether the original request had actually been received by the
target. This caused some endpoints to process the same event twice,
leading to duplicate charges for three customers this week.

Now we generate an idempotency key per delivery attempt and include
it in the header so receivers can deduplicate.

Fixes #1034
```

```
refactor: extract payment validation into dedicated module

Payment validation logic was scattered across three controllers,
making it difficult to enforce consistent rules. Centralizing it
into a PaymentValidator module makes the rules easier to audit
and update when regulations change.

No behavior change. All existing tests pass without modification.
```

### Bad Commit Messages (Avoid These)

```
fix stuff
```

```
update code
```

```
WIP
```

```
changes to user.ts, order.ts, and payment.ts
```

## Tips

- Write the commit message before you commit, not as an afterthought
- If you struggle to summarize the commit, it may be doing too much; consider splitting it
- Read your recent commit log; future-you will thank present-you for clear messages
- A commit message is a letter to your future self and your teammates
