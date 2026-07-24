# Java guidance (derived from the OMR/OpenJ9 C/C++ standard)

OpenJ9/OMR's own coding standard document (`references/coding-standard.md`) is
written for C and C++ — much of it (macros, header guards, pointer-vs-reference
passing, fixed-width types, tabs) is either meaningless or actively wrong advice in
Java. This file is **not** the OpenJDK/OpenJ9 Java style guide — it's the subset of
principles and conventions from the C/C++ standard that generalize cleanly to Java.
Use it as sensible baseline guidance when the exact project's Java style guide isn't
available, not as an authoritative Java standard.

If the user can point to the actual style guide the Java-side code follows (e.g. an
OpenJDK style doc or a project `CONTRIBUTING.md`), prefer that over this file.

## What transfers

**Naming**
- Methods and local/instance variables: camelCase (`getWidgetFactory()`,
  `heapSize`) — this already matches idiomatic Java.
- Classes: PascalCase (`WorkPackets`).
- Boolean-returning methods must be named so the return value's meaning is
  unambiguous: `isValid()`, not `checkValid()`.
- Don't abbreviate identifiers unless the abbreviation is standard industry usage.

**Switch statements**
- Every `switch` should have a `default:` case — even if it's just there to assert
  that it should be unreachable.
- Every case ends with an explicit `break` (or `return`/`continue`/`throw`) unless
  it's deliberately falling through — and if it is, mark it clearly (a `// falls
  through` comment, or Java's `@SuppressWarnings("fallthrough")` where supported)
  rather than leaving it to look like an oversight.
- Case labels with no code between them (grouped cases) don't need a fallthrough
  comment.

**Magic numbers**
- Avoid unexplained literal numbers in code (beyond -1, 0, 1, 2). Give them a name —
  a `static final` constant or an `enum`.

**Comments**
- Comments should explain *why* something is done or *what an algorithm is doing at
  a high level*, not narrate what the next line of code already says.
- Public API (methods, classes, fields others will call/see) should get real
  Javadoc (`/** ... */`) describing parameters, return values, units where relevant
  (bytes, percent, etc.), and any side effects on shared/global state.
- `//` line comments are completely normal in Java — unlike the C/C++ standard, do
  **not** try to avoid them.

**Control flow**
- Prefer a single, simple control path through a method where reasonable; avoid
  return points scattered across deeply nested branches when a linear structure
  would read more clearly. This is a readability preference, not a hard rule — take
  early returns/guard clauses where they genuinely simplify things, which is more
  idiomatic in Java than in the C/C++ standard's single-return preference.
- Avoid deep nesting; prefer extracting a well-named private method over adding
  another level of indentation.
- Minimize unnecessary `break`/`continue` in loops when the logic can read more
  simply without them, but don't fight the language — Java idioms lean on these more
  than the C/C++ standard does.

**Assertions**
- Use `assert` (or fail-fast checks / `Objects.requireNonNull`, `IllegalArgumentException`,
  etc.) to guard conditions that should be impossible — invalid parameters, null
  where null should never occur, states that indicate a logic bug rather than a
  legitimate runtime failure.
- Assertions are not a substitute for handling real, expected failure conditions
  (bad user input, I/O errors, etc.) — those need actual error handling.

**General style**
- One clear thing per line/statement — avoid dense, clever one-liners that pack in
  multiple operations.
- Readability over cleverness: prefer the version a reviewer can understand quickly
  over the version that shows off.
- Cut-and-paste code is a signal to extract a shared method.
- Don't reuse one local variable for multiple unrelated purposes.

## What does NOT transfer — don't apply these to Java

- Preprocessor rules (macros, `#ifdef`, header guards, include ordering) — no
  preprocessor in Java.
- Pass-by-address vs. C++ references — irrelevant; Java has neither, object
  arguments are always references.
- `const` pointer rules — no pointers; the rough analog is `final` on fields/locals/
  parameters that shouldn't be reassigned, but it's a much weaker guarantee than C's
  `const` and shouldn't be forced everywhere the C rule would apply it.
- Fixed-width integer type rules (`uint32_t` vs `int`) — moot; Java's primitive
  types are already fixed-width by the language spec.
- "Never use `//` comments" — the opposite is true in Java; use `//` freely for
  short/inline comments and `/** */` for Javadoc.
- Tabs for indentation — most Java style guides (including OpenJDK's) use spaces,
  commonly 4-space indent; don't carry over the C/C++ standard's tab requirement
  without checking the actual project convention.
- Member variable `_` prefix (`_heapSize`) — not idiomatic Java; typical convention
  is a plain field name (`heapSize`), disambiguated from a same-named parameter with
  `this.heapSize` rather than a naming prefix.
- Function-opening-brace-in-column-1 (OTBS for function definitions) — Java
  convention keeps the opening brace on the same line as the method signature.
- Enum wide-enum padding, struct/union rules, `typedef` conventions — no analog;
  Java enums and classes don't have these C memory-layout concerns.
