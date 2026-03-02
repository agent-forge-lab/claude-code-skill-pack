# Debug Detective

A systematic debugging skill for Claude Code. Provides a structured investigation process to find and fix bugs efficiently instead of guessing.

## When to Use

- A test is failing and you do not know why
- Users report unexpected behavior
- An error appears in logs or monitoring
- Something "used to work" but no longer does

## Investigation Process

### Step 1: Reproduce the Bug

Before investigating, confirm you can reproduce the issue:

1. Get the exact steps to trigger the bug
2. Note the expected behavior vs actual behavior
3. Identify the environment (OS, runtime version, config)
4. Run the reproduction and capture the error output

```
Reproduction template:

Environment: Node.js 22.x, macOS
Steps:
  1. Call createUser({ name: "", email: "test" })
  2. Observe the response
Expected: Validation error with field-level details
Actual: Unhandled TypeError: Cannot read properties of undefined
```

### Step 2: Gather Evidence

Collect data before forming hypotheses:

1. **Read the error message carefully** - It often tells you exactly what went wrong
2. **Check the stack trace** - Identify the origin file and line number
3. **Review recent changes** - Use `git log` and `git diff` to find what changed
4. **Check logs** - Look for related errors or warnings before the failure
5. **Inspect the state** - Add temporary logging to see variable values at key points

```bash
# Find recent changes to the failing file
git log --oneline -10 -- path/to/file.ts

# See what changed in the file
git diff HEAD~5 -- path/to/file.ts

# Search for related error patterns
grep -rn "ErrorClass" src/
```

### Step 3: Form Hypotheses

Based on evidence, list possible causes ranked by likelihood:

1. **Most likely**: The simplest explanation consistent with the evidence
2. **Possible**: Less obvious but still consistent
3. **Unlikely but worth checking**: Edge cases or environmental issues

For each hypothesis, identify what evidence would confirm or rule it out.

### Step 4: Test Hypotheses (One at a Time)

For each hypothesis, starting with the most likely:

1. Predict what you would see if this hypothesis is correct
2. Design a minimal test or check to verify
3. Execute the test
4. Record the result
5. Move to the next hypothesis if this one is ruled out

```
Hypothesis: The validation function receives undefined instead of the user object
Test: Add console.log(typeof input) before the validation call
Result: typeof input is "undefined" -- CONFIRMED

Root cause: The middleware that parses the request body was not applied
to this route.
```

### Step 5: Fix and Verify

Once you identify the root cause:

1. Write a test that reproduces the bug (it should fail)
2. Implement the fix
3. Run the reproducing test (it should pass)
4. Run the full test suite to check for regressions
5. Test the original reproduction steps manually

### Step 6: Prevent Recurrence

After fixing:

1. Consider if similar bugs could exist elsewhere
2. Add validation or guards to prevent the same class of bug
3. Update documentation if the fix reveals a non-obvious requirement
4. Consider adding a regression test

## Common Bug Patterns

### Off-by-One Errors
- Array indices starting at 0 vs 1
- Loop boundaries: `<` vs `<=`
- String slicing: inclusive vs exclusive end

### Null and Undefined
- Accessing properties on null/undefined objects
- Forgetting to handle optional values
- Async operations returning undefined on error

### Async/Timing Issues
- Race conditions between concurrent operations
- Missing `await` on async function calls
- Stale closures capturing old values

### Type Coercion
- Loose equality (`==`) vs strict equality (`===`)
- String-to-number conversion producing NaN
- Falsy values: `0`, `""`, `null`, `undefined`, `false`, `NaN`

### State Management
- Shared mutable state between components
- Stale cache entries
- Event handlers not being cleaned up

## Debugging Commands

```bash
# Run a specific test with verbose output
npx vitest run path/to/file.test.ts --reporter=verbose

# Run tests matching a pattern
npx vitest run -t "pattern"

# Check for TypeScript type errors
npx tsc --noEmit

# Find all usages of a function
grep -rn "functionName" src/
```

## Tips

- Resist the urge to change code before understanding the problem
- The bug is almost never where you first think it is
- If you have been stuck for 15 minutes, take a step back and re-examine your assumptions
- Rubber duck debugging works: explain the problem out loud or in writing
- The most recent change is the most likely culprit
