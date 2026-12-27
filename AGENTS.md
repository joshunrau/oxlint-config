# AGENTS.md

## Rules
- When your changes can affect `pnpm check`, run it and fix failures before finishing, unless the user or a skill says otherwise.
- Unless otherwise specified by the user, do not switch branches. Working directly on `main` is acceptable.
- Never edit `AGENTS.md` without the user's express approval, and keep any proposed edit as minimal as possible.

## Coding Guidelines
- **Correctness is structural, not vigilant.** By default, make invalid states impossible to write instead of relying on someone to catch them. If a human has to remember something, the compiler should enforce it.
- **Validate strictly at the boundary, trust inside.** Data is checked once, where it enters from outside the system's control (e.g., provided by the user), using and the interior has no defensive re-checks.
- **Handle only states that can occur**. Don't write branches for states the system rules out. Where nothing enforces that a state can't occur, fail loudly instead of falling back.
- **Names and types carry the meaning**. A name says what the thing is. When a name is another name plus a word, that word says how the two differ. Name functions for what they do, and include everything a caller needs to pick the right one.
- **Comments are rare.** If code needs a comment to be understood, it's usually wrong. Never comment what a function, type, or argument does. If such a comment is necessary, use a more descriptive name instead. Comment only when a competent reader would otherwise make a wrong change, because the code can't show a fact like an outside quirk or a hidden dependency. Section banners in long declaration files are fine.
- **Concentrate complexity, keep the periphery boring.** Put the sophistication in a small framework core so everyday code stays short, simple, and fully inferred. Clever call sites mean the cleverness is in the wrong place.

_Break any of these guidelines sooner than write anything outright barbarous._

## Conventions

Define Zod schemas for data validation; derive types via `z.infer` when needed:

```ts
export type $Entity = z.infer<typeof $Entity>;
export const $Entity = z.object({ ... });
```

A function that takes and returns a schema is named like a schema, with `$$` in place of `$`:

```ts
export function $$UniqueNonEmptyArray<T extends z.ZodType>(item: T) { ... }
```

## Types

Type safety takes precedence over convenience.

Advanced type-level constructs (e.g., conditional types, template literal types, inference extraction, mapped types) are a routine tool.
