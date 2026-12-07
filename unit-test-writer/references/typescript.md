# TypeScript testing reference

Read this when the target code is TypeScript or JavaScript (`package.json` / `tsconfig.json` present).

## Setup and conventions
- Detect the runner from `package.json` (dependencies, `scripts.test`) and config files: `vitest.config.*` → Vitest, `jest.config.*` → Jest, `node:test` usage → Node's built-in runner, `.mocharc*` → Mocha. Use what the project already uses. Do not add a runner.
- Test files: follow existing placement (`foo.test.ts` beside `foo.ts`, or a `__tests__/` folder). Reuse the project's import style (ESM vs CJS, path aliases).
- Import test globals explicitly if the project does (`import { describe, it, expect, vi } from 'vitest'`).
- Prefer `describe` per function and `it` per behavior.

## Parameterized template
```ts
import { describe, it, expect } from 'vitest';
import { parseAge } from './parseAge';

describe('parseAge', () => {
  it.each([
    { name: 'valid age', input: '25', want: 25 },
    { name: 'lower boundary', input: '18', want: 18 },
  ])('returns $want for $name', ({ input, want }) => {
    expect(parseAge(input)).toBe(want);
  });

  it.each([
    { name: 'empty string', input: '' },
    { name: 'negative', input: '-1' },
  ])('throws for $name', ({ input }) => {
    expect(() => parseAge(input)).toThrow();
  });
});
```
(`test.each` in Jest has the same shape.)

## Edge-case checklist for TypeScript
| Type | Always try |
|---|---|
| Numbers | 0, -0, -1, `NaN`, `Infinity`, `Number.MAX_SAFE_INTEGER` and one above it, float precision (0.1+0.2), `BigInt` if used |
| Strings | empty, single char, whitespace only, emoji / surrogate pairs (`'😀'.length === 2`), very long, special characters; locale-sensitive comparisons |
| Arrays | empty, one element, duplicates, sparse arrays, already sorted / reverse sorted, contains `undefined`/`null`, very large |
| Objects | missing optional fields, extra fields, `null` vs `undefined`, empty object, frozen object (mutation checks), prototype keys (`__proto__`) |
| null/undefined | each optional parameter omitted, explicitly `undefined`, explicitly `null` |
| Dates | invalid `Date`, leap day, month/year end, DST changes, time zones, epoch, far future |
| Async | resolved, rejected, never resolves, resolves after delay, called twice concurrently, unhandled rejection |
| JSON / external input | malformed, wrong types (only for functions that take untyped input at a boundary) |

**Type-safety note:** do not write `as any` tests that violate the declared types for internal, strictly-typed functions. Do test wrong-type and malformed input for functions at a boundary (parsing request bodies, `JSON.parse` results, env vars), where the runtime can differ from the types.

## Async code
```ts
await expect(fetchUser('bad-id')).rejects.toThrow('not found');
await expect(fetchUser('1')).resolves.toEqual({ id: '1' });
```
Always `await` or `return` the assertion; a forgotten `await` makes a test pass falsely. For timers use fake timers (`vi.useFakeTimers()` / `jest.useFakeTimers()`), advance time explicitly, and restore real timers afterward.

## Dependencies and mocks (Tier 2)
- Prefer passing a fake object as an argument when the function accepts dependencies (dependency injection). Use module mocking (`vi.mock`, `jest.mock`) only when the function imports its dependency directly.
- `vi.mock` / `jest.mock` calls are hoisted; define mock implementations inside the factory or use `vi.hoisted`.
- Reset between tests: `vi.restoreAllMocks()` / `jest.restoreAllMocks()` in `afterEach`, or rely on the project's config.
- Force failures: `mockRejectedValueOnce(new Error('timeout'))`, `mockResolvedValueOnce(null)`, malformed payloads.
- Clock: fake timers or `vi.setSystemTime(new Date('2024-02-29T00:00:00Z'))`. Randomness: mock `Math.random` or inject the generator.
- HTTP: use the project's existing approach (`msw`, `nock`, injected fetch). Do not add one.
- Assert on mock calls only when the call is the behavior (for example "calls `sendEmail` once with this address").

## Tier 3 techniques
- **Property-based:** use `fast-check` only if it is already a dependency (otherwise list it under "Not covered"):
```ts
import fc from 'fast-check';
it('round-trips', () => {
  fc.assert(fc.property(fc.string(), (s) => decode(encode(s)) === s));
});
```
- **Concurrency:** use `Promise.all` with simultaneous calls and assert on final shared state; check for ordering assumptions.

## Commands
Run only the new tests, with coverage limited to the target:
```bash
# Vitest
npx vitest run path/to/foo.test.ts --coverage --coverage.include=path/to/foo.ts

# Jest
npx jest path/to/foo.test.ts --coverage --collectCoverageFrom=path/to/foo.ts

# Node built-in runner
node --test path/to/foo.test.ts
```
Use the package manager the project uses (`pnpm exec`, `yarn`, `bun`) if a lockfile indicates it. If the coverage provider is not installed, run without coverage rather than installing it. If dependencies are missing (`node_modules` absent), do not install anything; report "could not run".
