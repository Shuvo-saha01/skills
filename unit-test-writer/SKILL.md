---
name: unit-test-writer
description: Writes unit tests for functions or methods in a systematic, tiered way, runs them, and reports the results without fixing anything. Use this skill whenever the user asks to write, add, generate, or improve unit tests, test a function, cover edge cases, or increase test coverage for specific code, even if they don't say "unit test" explicitly. Supports TypeScript and Go, and other languages by applying the same method. The agent works autonomously (no approval step) and never modifies source code or "fixes" failing tests; it reports instead.
---

# Unit Test Writer

Write focused, systematic unit tests for functions. Match the effort to the function: a three-line helper gets a handful of tests, a branching function with dependencies gets more. Never apply every technique to every function.

## Operating rules (read first)

1. **Work autonomously.** Do not ask the user to approve a case list and do not ask clarifying questions. If the function's intent is ambiguous, pick the most reasonable reading, write the tests for it, and record the assumption in the report.
2. **Never modify source code.** Only create or edit test files.
3. **Do not fix failures.** Write the tests, run them once, and report what happened. If a test fails or does not compile, do not rewrite it or the source to make it pass. Report the failure with a diagnosis instead (see Report).
4. **Derive expected values from the contract, not from running the code.** Decide what the function *should* return from its name, signature, docs, and callers. Never run the function and paste its output as the expected value; that bakes bugs into the tests.
5. **Test behavior, not implementation.** Assert on return values, errors, and observable side effects. Do not assert on private internals or on the exact sequence of internal calls unless the call itself is the behavior (for example "sends exactly one email").

## Workflow

### 1. Locate and detect
- Identify the target function(s). If the user named a file or package, cover its exported/public functions; if they named a function, cover only that one.
- Detect the language from file extensions and config files (`go.mod` → Go, `package.json` / `tsconfig.json` → TypeScript). Read the matching file from `references/` now:
  - Go → `references/go.md`
  - TypeScript → `references/typescript.md`
  - Other language → no reference file; apply the method below using that language's standard test framework, and note in the report that no language reference was used.

### 2. Understand the function
Read the function body, its types/signature, doc comments, and a few call sites. Write down for yourself:
- Inputs: types, ranges, units, nullability
- Outputs and error returns
- Side effects (DB, filesystem, network, global state, clock, randomness)
- Any numeric thresholds or limits in the code

Look at existing tests in the same package or directory. Match their framework, naming, file location, helpers, and style. Do not introduce a new test library if one is already in use.

### 3. Triage into a tier
Pick the **lowest** tier that fits. Higher tiers include everything below them.

| Tier | Use when the function... |
|---|---|
| 0 | is pure and simple: no branching or only trivial branching |
| 1 | has real logic: multiple branches, loops, thresholds, or several outcomes |
| 2 | has dependencies or state: I/O, DB, network, clock, randomness, or internal state across calls |
| 3 | is critical or complex AND matches a Tier 3 trigger (below), or the user asked for it |

### 4. Derive the cases

**Tier 0: always**
- Happy path: one or two typical inputs with the expected output
- Edge values from each input's type (use the language reference's checklist): empty, zero, negative, single element, null/nil, very large
- Every error the function can return or raise: one test per distinct error
- Output shape on empty or minimal input (for example empty collection vs nil/null)

**Tier 1: add**
- Boundary values for every threshold in the code: just below, exactly on, just above
- One test per branch arm (`if`/`else`, every `switch`/`case` including default)
- Loops: zero, one, and many iterations; early exit paths
- Early returns and guard clauses
- Group related cases into a table-driven / parameterized test instead of many near-identical tests

**Tier 2: add**
- Replace each dependency with a fake or mock so tests are deterministic (clock, randomness, network, DB, filesystem)
- Force each dependency failure the function handles: error return, timeout, empty result, malformed data
- Verify side effects happened exactly when expected and did not happen on failure paths
- If the unit has state: test every valid transition and at least one invalid transition

**Tier 3: add, only when triggered**
Triggers: parsers/decoders, encode/decode pairs, serializers, anything with a clear invariant, code with shared mutable state or concurrency, or the user explicitly asks.
- Property-based or fuzz test for invariants (round-trip, idempotence, output never negative, length preserved, sorted output)
- Concurrency test (simultaneous calls, race detector where available)
- Pairwise combinations when there are many independent parameters

Do not run mutation testing or other heavy analysis unless the user asks.

### 5. Write the tests
- One behavior per test case. Descriptive names that state the scenario and expectation (`returns error when balance is insufficient`).
- Arrange, Act, Assert structure, visually separated.
- Keep tests independent: no shared mutable state, no dependence on execution order.
- No logic in tests (no loops or conditionals computing expected values). Hard-code expected values.
- No duplicate cases. If two cases exercise the same equivalence class and the same boundary, keep one.
- Do not test third-party library behavior or trivial getters/setters.
- Put the tests where the project convention says (same directory or `__tests__`, `_test.go` next to the source, and so on).

### 6. Run the tests once
- Run only the new or changed tests, using the command in the language reference.
- Include coverage in the same run if the language reference gives a cheap command for it.
- Capture the result. Do not iterate, retry with edits, or fix anything.
- If the test runner or dependencies are missing, do not install anything; report that the tests could not be run and why.

### 7. Report
Reply with a short report in this shape:

```
## Test report: <function or package>

**Tier used:** <0-3> (<one-line reason>)
**Files:** <test files created/edited>
**Result:** <N passed, M failed, K skipped> | could not run: <reason>

### Failures
For each failing or non-compiling test:
- `<test name>`: <what it expected vs what happened>
  Diagnosis: likely source bug | likely test mistake | unclear
  Why: <one or two sentences>

### Assumptions
- <each place where intent was ambiguous and what you assumed>

### Coverage (if measured)
- <coverage % for the target; list uncovered branches in the target function, if any>

### Not covered
- <known gaps: skipped Tier 3 techniques, behaviors you could not test, and why>
```

Keep it factual and short. Do not include suggested patches. If everything passed, say so plainly and still list assumptions and gaps.
