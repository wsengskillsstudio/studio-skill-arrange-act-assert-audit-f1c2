---
name: arrange-act-assert-audit
description: Audits test files to ensure they follow the Arrange-Act-Assert pattern, flagging mixed or unclear structure and suggesting refactorings for clarity. Use when reviewing test code, analyzing .test. or .spec. files, or checking test structure quality.
---

# Arrange-Act-Assert Test Audit

This skill analyzes test files to verify they follow the Arrange-Act-Assert (AAA) pattern, a widely-adopted structure that improves test readability by clearly separating setup, execution, and verification phases. It produces a detailed report identifying well-structured tests, those with mixed or unclear patterns, and actionable refactoring suggestions.

## When this skill triggers

- ensure tests use arrange act assert
- check if tests follow AAA pattern
- when reviewing test files for structure
- when changes include .test. or .spec. files

## Inputs

- **test_files** — Path(s) to test file(s) or directory containing test code.

## Outputs

- **aaa_report** — Markdown report listing tests with clear AAA structure, those with mixed structure, and refactoring suggestions.

## How to perform this task

1. **Identify test files**: If `test_files` is a directory, recursively find files matching common test patterns (`.test.`, `.spec.`, `_test.`, `test_`). If it's a single file or list, use those directly.

2. **Parse each file**: Read the file content and identify individual test cases. Recognize framework-specific patterns:
   - JavaScript/TypeScript: `it()`, `test()`, `describe()` blocks
   - Python: functions/methods starting with `test_`, unittest `TestCase` methods
   - Ruby: RSpec `it`, `describe`, `context` blocks
   - Java: methods annotated with `@Test`
   - Go: functions named `TestXxx(t *testing.T)`

3. **Skip non-test code**: Ignore helper functions, test utilities, shared fixtures, and setup/teardown hooks that aren't actual test cases. Look for clues like missing assertions, purely declarative code, or utility naming patterns.

4. **Analyze each test for AAA structure**:
   - **Arrange**: Setup code including variable declarations, object instantiation, mock configuration, fixture loading. Recognize implicit arrange via framework features (pytest fixtures, RSpec `let`, beforeEach hooks).
   - **Act**: The single operation being tested — typically one method call, function invocation, or state transition. Should be easy to spot.
   - **Assert**: Verification statements using assertion libraries (expect, assert, should, etc.). May include multiple assertions if they verify the same logical outcome.

5. **Classify each test**:
   - **Clear AAA**: The three phases are distinct and in order. Implicit arrange (via fixtures) is acceptable if documented.
   - **Mixed/Unclear**: Multiple act steps, assertions before the main action, arrange steps scattered throughout, or assert-act-assert patterns.
   - **Short/Obvious**: Very brief tests (3-5 lines) where structure is self-evident — don't flag these unless truly problematic.
   - **Non-AAA Pattern**: Integration tests with multiple interactions, property-based tests with generated inputs, snapshot tests, or other legitimate non-AAA approaches — note but don't criticize.

6. **Generate refactoring suggestions** for mixed/unclear tests:
   - If multiple act steps: "Consider splitting into separate test cases, one per behavior"
   - If assertions precede the main action: "Move assertions after the act phase or extract precondition checks to arrange"
   - If arrange is scattered: "Group all setup code before the action. Extract complex setup into a helper method or fixture"
   - If act phase is unclear: "Isolate the single operation under test. Consider adding a blank line or comment to delineate phases"
   - If too many unrelated assertions: "Verify only one behavior per test. Split into focused test cases"

7. **Compile the markdown report** with these sections:
   - **Summary**: Total tests analyzed, count by category (clear AAA, mixed, unclear, non-AAA patterns)
   - **Clear AAA Tests**: Brief list with file:line references (no details needed)
   - **Mixed/Unclear Structure**: One subsection per flagged test showing file path, test name, explanation of the issue, and specific refactoring suggestion
   - **Non-AAA Patterns Detected**: Note tests that intentionally use different patterns (with context on why that's acceptable)
   - **Recommendations**: 2-4 high-level takeaways (e.g., "Consider adding blank lines between AAA phases" or "Extract repeated setup into fixtures")

8. **Handle edge cases gracefully**:
   - For framework-specific idioms (RSpec `let!`, pytest `autouse` fixtures), acknowledge them in the report as implicit arrange
   - For very short tests (1-2 lines), don't flag structure issues unless the action and assertion are genuinely unclear
   - For test utilities, note them separately and don't penalize for missing AAA
   - For integration/E2E tests with multiple steps, note the pattern but explain why AAA may not apply

9. **Return the report**: Write the markdown report to a file (suggested: `aaa-audit-report.md`) or output it directly, depending on the tool context.

## Failure modes

- File is a test utility or helper, not actual test cases
- Framework-specific idioms (e.g., RSpec let blocks) blur the arrange phase
- Short tests flagged unnecessarily when structure is already obvious
- Non-standard test patterns (integration, property-based, snapshots) don't map cleanly to AAA

**Mitigation strategies**:
- Use heuristics to distinguish test cases from utilities (presence of assertions, test naming conventions, framework decorators)
- Document framework idioms in the report rather than flagging them as violations
- Apply a length threshold — don't flag tests under 5-6 lines unless the issue is egregious
- Maintain a list of recognized non-AAA patterns and treat them as informational rather than problematic

## Example report structure

```markdown
# Arrange-Act-Assert Audit Report

**Files analyzed**: 12  
**Total tests**: 87  
**Clear AAA structure**: 64  
**Mixed/Unclear**: 18  
**Non-AAA patterns**: 5  

## Clear AAA Tests
- `src/user.test.js:15` — `should create user with valid email`
- `src/user.test.js:28` — `should reject invalid email format`
- ... (64 total)

## Mixed/Unclear Structure

### `src/order.test.js:42` — `should process payment and send confirmation`
**Issue**: Multiple act steps (processPayment, sendConfirmation) with assertions interspersed.  
**Suggestion**: Split into two tests: one for payment processing, one for confirmation sending. Each should have a single act step.

### `src/cart.test.js:88` — `should update quantity`
**Issue**: Assertion before the main action (checking initial state).  
**Suggestion**: Move the initial state check to the arrange phase as a precondition comment, or remove if the test setup guarantees it.

## Non-AAA Patterns Detected

### `src/integration.test.js:120` — `end-to-end checkout flow`
**Pattern**: Integration test with multiple interactions (add item, apply coupon, submit order, verify email).  
**Note**: This is appropriate for integration tests. Consider adding comments to mark major phases.

## Recommendations
1. Add blank lines between arrange, act, and assert phases for visual clarity
2. Extract complex setup into fixtures or helper methods
3. Use comments (`// Arrange`, `// Act`, `// Assert`) in tests with non-obvious structure
4. Split tests with multiple behaviors into focused single-behavior tests
```