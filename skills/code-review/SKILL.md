# Code Review

A systematic code review skill for Claude Code. Provides a structured checklist and process for thorough, actionable code reviews.

## When to Use

- Reviewing a pull request or merge request
- Auditing code before a release
- Reviewing your own code before committing

## Review Process

### Step 1: Understand Context

Before looking at the code:

1. Read the PR description, linked issue, or ticket
2. Understand the purpose of the change
3. Check the scope: what files are modified and why
4. Note the base branch and any related PRs

### Step 2: High-Level Review

Scan the entire changeset first:

1. Does the change accomplish what the description claims?
2. Is the scope appropriate (not too large, not mixing concerns)?
3. Are there any files that seem unrelated to the stated purpose?
4. Is the architecture and approach sound?

### Step 3: Detailed Code Review

Go through each file with this checklist:

#### Correctness
- [ ] Does the logic handle all expected inputs?
- [ ] Are edge cases covered (null, empty, boundary values)?
- [ ] Are error conditions handled appropriately?
- [ ] Do async operations handle failures and timeouts?

#### Security
- [ ] No hardcoded secrets, tokens, or credentials
- [ ] User input is validated and sanitized
- [ ] No SQL injection, XSS, or command injection risks
- [ ] Authentication and authorization checks are in place
- [ ] Sensitive data is not logged or exposed

#### Performance
- [ ] No unnecessary loops or redundant computations
- [ ] Database queries are efficient (no N+1 problems)
- [ ] Large data sets are paginated or streamed
- [ ] No memory leaks (event listeners removed, resources cleaned up)

#### Readability
- [ ] Variable and function names are descriptive
- [ ] Complex logic has explanatory comments (why, not what)
- [ ] Functions are focused (single responsibility)
- [ ] No dead code or commented-out code

#### Testing
- [ ] New code has corresponding tests
- [ ] Tests cover happy path and error cases
- [ ] Test names describe the expected behavior
- [ ] Mocks and stubs are used appropriately

#### Dependencies
- [ ] New dependencies are justified and vetted
- [ ] No unused dependencies added
- [ ] Version constraints are appropriate

### Step 4: Write Review Comments

For each issue found:

1. **Location**: Specify the file and line number
2. **Category**: Label it (bug, security, performance, style, question)
3. **Severity**: Critical (must fix), Suggestion (nice to have), or Nitpick
4. **Explanation**: Describe the problem clearly
5. **Suggestion**: Offer a concrete fix or alternative when possible

### Step 5: Summarize

Write a review summary that includes:

1. Overall assessment (approve, request changes, or needs discussion)
2. Key findings grouped by severity
3. Positive feedback on well-written code
4. Questions about design decisions

## Review Comment Templates

### Bug Found
```
[Bug] file.ts:42
The condition checks `length > 0` but does not handle the case where
the array is undefined. This will throw a TypeError in production.

Suggestion: Add a null check: `if (items?.length > 0)`
```

### Security Issue
```
[Security - Critical] auth.ts:15
User-supplied input is passed directly to the SQL query without
parameterization. This creates a SQL injection vulnerability.

Suggestion: Use parameterized queries instead of string concatenation.
```

### Suggestion
```
[Suggestion] utils.ts:88
This loop could be simplified using Array.filter() and Array.map(),
which would make the intent clearer.
```

## Guidelines for Reviewers

- Be respectful and constructive
- Focus on the code, not the author
- Ask questions instead of making assumptions
- Acknowledge good patterns and improvements
- Distinguish between personal preference and objective issues
- Keep comments actionable and specific
