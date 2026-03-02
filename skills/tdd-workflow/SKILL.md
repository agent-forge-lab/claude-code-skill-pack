# TDD Workflow

A structured Test-Driven Development workflow skill for Claude Code. Guides you through the Red-Green-Refactor cycle with automated test execution and incremental development.

## When to Use

- Starting a new feature or module
- Fixing a bug (write a failing test first, then fix)
- Refactoring existing code with confidence

## Workflow

### Step 1: Understand the Requirement

Before writing any code, clarify the requirement:

1. Read the related issue, ticket, or user request
2. Identify the expected inputs and outputs
3. List edge cases and error scenarios
4. Confirm the scope (what is NOT included)

### Step 2: Write a Failing Test (Red)

Create a test file BEFORE the implementation file:

1. Create or open the test file (e.g., `feature.test.ts`)
2. Write ONE test case for the simplest behavior
3. Use descriptive test names that explain the expected behavior
4. Follow the Arrange-Act-Assert pattern:
   - **Arrange**: Set up test data and dependencies
   - **Act**: Call the function or method under test
   - **Assert**: Verify the result matches expectations
5. Run the test and confirm it FAILS

```
Example test structure:

test("returns empty array when no items match the filter", () => {
  // Arrange
  const items = [{ name: "a", active: false }, { name: "b", active: false }];

  // Act
  const result = filterActive(items);

  // Assert
  expect(result).toEqual([]);
});
```

### Step 3: Write Minimal Code (Green)

Implement just enough code to make the test pass:

1. Create the implementation file
2. Write the MINIMUM code to pass the failing test
3. Do NOT add extra logic, error handling, or optimizations yet
4. Run the test and confirm it PASSES
5. If it fails, fix the implementation (not the test)

### Step 4: Refactor (Refactor)

Improve the code while keeping tests green:

1. Look for duplication, unclear naming, or complex logic
2. Extract functions, rename variables, simplify conditions
3. Run ALL tests after each change
4. If any test fails, undo the last change and try a different approach
5. Do NOT change test expectations during refactoring

### Step 5: Repeat the Cycle

Add the next test case and repeat:

1. Pick the next behavior to implement
2. Write a failing test for it
3. Make it pass with minimal code
4. Refactor if needed
5. Continue until all requirements are covered

## Test Organization Guidelines

- One test file per module or feature
- Group related tests with `describe` blocks
- Test names should read as specifications:
  - Good: "rejects passwords shorter than 8 characters"
  - Bad: "test password validation"
- Keep each test independent (no shared mutable state)
- Use factory functions or fixtures for complex test data

## Edge Cases Checklist

Always consider tests for:

- Empty inputs (empty string, empty array, null, undefined)
- Boundary values (0, 1, max, min)
- Invalid inputs (wrong type, malformed data)
- Error conditions (network failure, missing file)
- Concurrent or async scenarios

## Commands

After writing each test or implementation change, run:

```bash
# Run all tests
npm test

# Run a specific test file
npx vitest run path/to/file.test.ts

# Run tests in watch mode during development
npx vitest path/to/file.test.ts
```

## Tips

- If you cannot write a test, the requirement is not clear enough
- If the test is hard to write, the design may need improvement
- Small cycles (1-5 minutes per Red-Green-Refactor) keep momentum
- Commit after each Green phase for easy rollback
