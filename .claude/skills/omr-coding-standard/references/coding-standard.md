# OMR / OpenJ9 C and C++ Coding Standard (Reference)

Source: eclipse-omr `doc/CodingStandard.md`. This is the full reference — consult
specific sections as needed rather than re-reading the whole thing for small tasks.

## Table of contents
1. Statement of principles
2. Applying the rules
3. ISO/ANSI rules
4. Brace style
5. Indentation
6. Switch statements
7. Formatting conditions
8. Parameter passing
9. Macros
10. Return statements
11. Header files
12. const pointers
13. Variable declarations
14. Organizing C++ classes
15. Whitespace
16. Infinite loops
17. Operators
18. Enums
19. Function calls that don't fit on one line
20. Comments
21. Naming conventions
22. Data types
23. Library functions
24. Warnings and errors
25. Control flow / best practices
26. Assertions
27. Cut and paste / local variable reuse / magic numbers
28. Debugging and function pointers
29. Math (overflow, underflow, casts)
30. C++ namespace-qualified definitions
31. Platform macros

---

## 1. Statement of principles

- All code is intended to be readable, even at the cost of a little extra typing.
- Don't write code to be clever — spend that cleverness on the algorithm instead.
- Keep code simple: short "sentences", clear "vocabulary", well organized "paragraphs".
  Try to do only one thing per line.
- Comments explain *why*, not *how*. Well-written code shouldn't need comments to
  explain how it works.
- OMR targets portability — avoid bleeding-edge language features that limit it.

## 2. Applying the rules

- Standards evolve; older code may not fully conform, but the goal is to keep moving
  code closer to the standard as it's touched.
- Exceptions are allowed in extreme circumstances (e.g. large pre-existing code
  contributions where manual rewriting would risk introducing bugs).
- **New code** should conform to the rules.
- **Old code** being rewritten or significantly modified should be updated to conform.
- For small changes to a large function, keep consistent with that function's existing
  style rather than mixing styles.
- **Common sense**: rules were made to be broken with judgment — but disagreement
  with the standard is not, itself, "common sense."
- All C code targets C99 compilers; no need to support pre-ANSI (K&R) compilers, and
  C++11 features can't be relied on. The ANSI unique-first-6-characters naming rule
  does not need to be honored.

## 3. ISO/ANSI rules

Functions that take no arguments are declared and defined with `void` in the
parameter list.

```c
/* Correct */
int
myFunction(void)
{
    statements;
}

/* Wrong */
int
myFunction()
{
    statements;
}
```

**Why:** mixing K&R and ANSI style causes real bugs; ANSI compilers are pervasive;
prototyping catches bugs that an empty parameter list would miss, and an empty list
can also produce warnings and loses type safety.

## 4. Brace style

Brace style is OTBS (One True Brace Style / K&R style). Function opening braces go in
column 1; control-statement opening braces stay on the same line.

```c
/* Correct */
int
myFunction(void)
{
    statements;
}

if (predicate) {
    doThis();
} else {
    doTheOther();
}
```

Always match open/close braces, including inside `#ifdef`s — brace counts must
balance regardless of which branch is compiled:

```c
/* Correct */
if (
#ifdef FOO
    condition1
#else
    condition2
#endif
    ) {
    statements;
}

/* Wrong: braces don't balance textually */
#ifdef FOO
if (condition1) {
#else
if (condition2) {
#endif
    statements;
}
```

**All** `if`, `for`, `while`, `do`, and other control statements must use braces, even
for a single statement:

```c
/* Correct */
if (foo) {
    doSomething();
}

/* Wrong */
if (foo) doSomething();
```

**Why:** a consistent brace style is faster to read and write, matching braces make
blocks easy to identify, and single-line bodies without braces make it impossible to
set a breakpoint on the conditional itself.

## 5. Indentation

- Indent with **tabs**, not spaces. A tab is typically 4 spaces wide.
- `case`/`default` labels are indented to the same level as the enclosing `switch`
  (not indented further) — see switch example below.

## 6. Switch statements

```c
/* Correct */
switch (foo) {
case 1:
    doCaseOne();
    break;
case 2:
    doCaseTwo();
    break;
default:
    doDefaultCase();
    break;
}
```

- Case labels align with `switch`, not indented an extra level.
- Always include a `default:` label, even if only to assert unreachability:

```c
default:
    assertUnreachable();
```

- Always include a trailing `break` (or equivalent) — every `switch` should have one,
  including `default`.
- `break` goes on its own line ("one thing per line").
- Avoid fall-through where possible. When it's needed, mark it explicitly:

```c
case 2:
    doCaseTwo();
    /* FALLTHROUGH */
case 3:
    doCaseThree();
    break;
```

  - Exception: labels with no code between them (e.g. `case 4: case 5:`) don't need
    the comment.

**Why:** indenting case labels wastes horizontal space; fall-through is unusual and
should be called out explicitly (tools like Lint recognize the FALLTHROUGH comment);
a `default:` assertion helps catch bugs.

## 7. Formatting conditions

- Put the **rvalue on the left** when comparing an lvalue and rvalue for
  equality/inequality: `if (0 == value)`, not `if (value == 0)`.
- Put the **constant on the left** when comparing a function result to a constant:
  `if (0 == helperFunction(...))`.
- Avoid long conditions if they can be simplified. When unavoidable, start
  continuation lines with `&&`/`||`, and put `) {` alone on its own line:

```c
if ((value1 == option1)
    && ((value2a == option2) || (value2b == option2))
    && (value3 == option3)
    ) {
    ...
}
```

- Use parentheses to make order of operations explicit, even when technically
  unambiguous: `result = (size * count) + offset;`
- Never combine assignment and a test, **except** in a `while` loop, where an
  explicit test is still required:

```c
/* Correct */
while (NULL != (cursor = getNext(iterator))) {
    ...
}

/* Wrong */
while (cursor = getNext(iterator)) {
    ...
}
```

- Prefer positive conditions over negative ones when possible.
- For range comparisons of the form `min <= value <= max`, write it in that visual
  order: `if ((0 <= logLevelValue) && (logLevelValue <= 4))`.

**Why:** rvalue-on-the-left prevents an accidental `=`/`==` typo from compiling;
small-constant-on-the-left improves readability; long condition chains hurt
readability; `) {` on its own line clearly marks where the condition ends and the
block begins; combining assignment and test violates "one thing per line."

## 8. Parameter passing

- Pass objects/structures **by address** (`*`), not by C++ reference (`&`) or value.
- Any parameter that needs updating should also be passed by address.
- Pass non-object parameters that aren't updated **by value**.
- Document pointer parameters as `[in]`, `[out]`, or `[in,out]`.
- Exception: very simple C++ objects (e.g. base-type wrappers) may be passed by
  value.

```c
/* Correct */
void
myFunction(MyObject *arg);

/* Wrong */
void
myFunction(MyObject& arg);
```

**Why:** references hide the fact that a pointer is being passed and make it
impossible to pass `NULL`; being explicit about pass-by-address is preferred.

## 9. Macros

- Keep macros short (2–3 lines); if longer, write a real function/subroutine
  instead.
- Macros must be self-contained/context-free — don't rely on variable names from the
  call site. If context is genuinely needed, use a setup macro to declare it (e.g.
  `OMRPORT_ACCESS_FROM_OMRPORT()`).
- Don't rely on recursive macro evaluation (not strictly ISO-compliant even where
  supported).
- Always parenthesize macro arguments: `#define FOO(x) ((x) + 1)`, not
  `#define FOO(x) x+1`.
- If a macro needs a scope, use `do { ... } while (0)`, not a bare `{ ... }`.
- Multi-line macros start the body on its own line after the backslash.
- Avoid deep `#ifdef` nesting — use `#elif` instead.
- Use function-style macros for anything that "does something"; use plain
  object-like macros only for constants:

```c
#define DOIT() doSomething()   /* correct */
#define MAX 23                 /* correct */

#define DOIT doSomething()     /* wrong: hides that it's a call */
#define MAX() 23               /* wrong: hides that it's a constant */
```

**Why:** `do {} while (0)` forces a trailing semicolon and makes the macro behave
like a real statement/function call, avoiding a class of subtle bugs from a bare
brace block followed by `;`.

## 10. Return

- Don't parenthesize the return value: `return 0;`, not `return (0);`.
- Prefer a **single return point** where practical:

```c
/* Correct */
int32_t result = 0;
if (NULL != input) {
    result = input->size;
}
return result;

/* Wrong */
if (NULL == input) {
    return 0;
} else {
    return input->size;
}
```

**Why:** `return` is an unstructured jump, similar to `goto`; multiple return points
make control flow harder to follow.

## 11. Header files

- Wrap every header in an include guard:

```c
#if !defined(FILENAME_HPP_)
#define FILENAME_HPP_
...
#endif /* !defined(FILENAME_HPP_) */
```

- Use `<angle brackets>` for system headers, `"double quotes"` for OMR headers.
- Organize `#include`s into four groups, each sorted alphabetically:
  1. The matching header for this module/class (e.g. `ThisClass.hpp` in
     `ThisClass.cpp`)
  2. System headers (`string.h`, `math.h`, ...)
  3. OMR C headers (`.h`)
  4. OMR C++ headers (`.hpp`)
- Don't design ordering dependencies into header files.

## 12. const pointers

- Function arguments, temporaries, and class data members that only ever get read
  should be `const` pointers (or `const` scalars).

```c
void
doSomething(const SomeOptions *options)
{
    const uint32_t optionsCount = options->count;
    ...
}
```

**Why:** `const` is a compiler-checked contract between caller and callee, improves
readability by distinguishing true variables from fixed values, and may enable
better optimization.

## 13. Variable declarations

- Never declare more than one variable per line; always initialize each variable.

```c
/* Correct */
int32_t x = 0;
int32_t *y = NULL;

/* Wrong */
int32_t x, *y;
```

- In C code, declare variables at the top of their scope (some C compilers, e.g.
  MSVC, require this); in C++, variables may be declared anywhere in scope.
- Declare variables in the innermost possible scope — **except** variables used only
  inside a `switch`, which may be declared in the enclosing scope.
- Always put a space on both sides of `=` in an initialization: `int32_t x = 0;`,
  not `int32_t x=0;`.

## 14. Organizing C++ classes

Divide a class into three commented sections, in this order, each with explicit
private/protected/public subsections (don't rely on default visibility). Nested
types go in Data members. Every data member needs a comment describing its purpose.
Fully empty sections may be omitted entirely.

```cpp
class MyClass : public MySuperClass
{
    /*
     * Data members
     */
private:
protected:
public:
    ...

    /*
     * Function members
     */
private:
protected:
public:
    ...

    /*
     * Friends
     */
    ...
};
```

## 15. Whitespace

- Space on both sides of most operators, and between keywords and their
  parenthesized list/condition, and between that and the opening brace:
  `if ((count + 1) == limit) {`
- No space between a function name and its parameter list: `helper(0, count);`
- No space between `sizeof` and its operand.
- Use blank lines to divide code into "paragraphs"; always put a blank line between
  functions.

## 16. Infinite loops

Prefer `for (;;)` as the idiom for an infinite loop.

## 17. Operators

- Discourage `++`/`--`; prefer `+= 1` / `-= 1` — **except** in `for` loop headers,
  where `++`/`--` is the pervasive, accepted idiom.
- Use parentheses for order of operations unless truly unambiguous; when in doubt,
  add parentheses.

## 18. Enums

Any enum that might be visible outside a single file needs a dummy final member
forcing a 4-byte representation:

```c
typedef enum Color {
    RED,
    GREEN,
    BLUE,
    Color_EnsureWideEnum = 0x1000000 /* force 4-byte enum */
} Color;
```

**Why:** compilers may otherwise use less than 4 bytes for an enum, and some legacy
code assumes enums round-trip through a 4-byte int; mismatched enum sizes across
translation units compiled with different options has caused real bugs. This
approach is portable, unlike compiler-specific pragmas.

## 19. Function calls that don't fit on one line

When a call's parameter list doesn't fit on one line:
- Start the parameter list on a new line right after the opening paren, OR
- Keep some parameters on the first line and wrap the rest, aligned reasonably with
  the opening bracket.
- Indent the parameter list by at least one tab, consistently across lines.
- Don't obscure the function name — that's the point of these rules.

```c
/* Correct */
resultLength = convertString(
    srcFormat, destFormat,
    inBuffer, inBufferSize, result, bufferLength);

/* Also correct */
resultLength = convertString(srcFormat, destFormat,
    inBuffer, inBufferSize, result, bufferLength);
```

One parameter per line is fine but can burn a lot of vertical space — use judgment.

## 20. Comments

- Comments explain *why*, not *what the code already says*.
- TODOs are fine during development, ideally paired with an assertion marking the
  gap.
- Use professional language — no slang or anything unfit for a customer to read.
- Use `/* */` comments, even in C++ — never `//` (forbidden entirely in C code, for
  C89 compatibility; avoided in C++ too, for easy switching between the two).
- Multi-line comments use Java style, with the closing `*/` alone on its own line:

```c
/* This is a long comment
 * that spans many lines
 * and this is how it
 * should look.
 */
```

- Comments go on their own line, not trailing after code — except very short (1–3
  word) trailing comments, which are acceptable.
- Don't comment out code to disable it — use `#if 0` / `#endif` instead (keeps real
  comments distinguishable from dead code, and nests properly).
- Non-static function declarations get a strategic Doxygen comment **in the header**
  (don't duplicate it in the `.c`/`.cpp` file). It should describe intent well enough
  that someone could reimplement the function from the comment alone. Describe every
  parameter and return value, including units/quantity type (bytes, percent, etc.),
  and any global data the function reads or modifies.

```c
/**
 * Determine the quantity of widgets required to make
 * the desired number of gadgets.
 * @param[in] gadgetFactory the gadget factory
 * @param[in] gadgetsRequired the number of gadgets required
 * @return kilograms of widgets required
 */
uint32_t
getWidgetsRequired(GadgetFactory *gadgetFactory, uint32_t gadgetsRequired);
```

- Struct/class/union members get a trailing Doxygen comment describing their use
  (with units where relevant):

```c
typedef struct WidgetData {
    uint32_t widgetSize; /**< The size of each widget, in bytes */
    float widgetRate;    /**< The rate at which widgets are delivered, in widgets/sec */
} WidgetData;
```

- Every conditional-compilation directive (`#if`/`#ifdef`/`#ifndef`/`#else`/`#elif`/
  `#endif`) should be commented with the condition it closes or continues:

```c
#if defined(__cplusplus)
...
#endif /* defined(__cplusplus) */

#if defined(A) || defined(B)
...
#elif !defined(C) /* defined(A) || defined(B) */
...
#else /* !defined(C) */
...
#endif /* defined(A) || defined(B) */
```

## 21. Naming conventions

**Header files:** class headers share the class's exact name; other headers are all
lowercase.

**Modules:** all lowercase, no prefixes (e.g. no `MM_`).

**Classes (C++):**
- Start with an uppercase letter, camel case: `WorkPackets`.
- Separate `.cpp`/`.hpp` files per class (omit the `.cpp` if it'd be empty).

**Functions and methods:**
- Start lowercase, camel case: `getWidgetFactory()`.
- Acronyms are all-uppercase, except when they're the first word, in which case
  they're all-lowercase: `restartGC()`, `gcHelperFunction()`.
- No underscores in method names, though a leading underscore-free "namespace"
  prefix is allowed where already established: `omrpool_startDo()`.
- Boolean-returning functions must be named unambiguously after the truth value:
  `isValid()`, not `checkValid()`.

**Variables:**
- Start lowercase, camel case: `heapSize`.
- C++ member variables get a leading underscore: `_heapSize`.
- Never use identifiers starting with underscore + capital letter (`_S` etc.) —
  those are reserved for the compiler.
- Don't abbreviate unless the abbreviation is standard industry usage (e.g. use
  "resolve", not "reslv"). Applies to all identifiers.

**Macros:** capitalized: `#define INVARIANT_SNIPPET_LENGTH 18`.

**Typedefs:**
- Always `typedef` C enums/structs/unions (not required in C++, but keep it
  consistent).
- Use the **same name** for the struct tag and the typedef.
- Never `typedef` a pointer to a struct — it hides the pointer.

```c
/* Correct */
typedef struct MyStruct {
    char *string;
    uint32_t value;
} MyStruct;

/* Wrong: no struct tag */
typedef struct {
    char *string;
    uint32_t value;
} MyStruct;

/* Wrong: pointer typedef */
typedef struct MyStruct {
    ...
} MyStruct, *MyStructp;
```

## 22. Data types

- Prefer fixed-width types: `uint8_t`, `int32_t`, etc. Avoid `int`/`long`, which vary
  in size across platforms.
- Exception: standard-library or platform-specific functions may need their native
  types (`char`, `size_t`, `DWORD`, ...).
- Exception: C strings should be `char *` / `const char *`, not `uint8_t *`.
- Use `double` for floating point unless there's a compelling reason to use `float`.

## 23. Library functions

OMR code should rely only on the most rudimentary standard-library functions —
generally `<string.h>`, `<stdarg.h>`, and `<math.h>` (use `<ctype.h>` with care).
Specific replacements:

| Avoid | Use instead |
|---|---|
| `sprintf()` | `omrstr_printf()` (port library) |
| `printf()` | `omrtty_printf()` (port library) |
| `stricmp()` | — (non-standard; don't use) |
| `strdup()` | — (non-standard; don't use) |
| `malloc()`/`calloc()`/`realloc()`/`alloca()`/`free()` | port library memory management |
| `tolower()`, `toupper()`, `strcasecmp()`, `strncasecmp()` | `j9_cmdla_tolower()`, `j9_ascii_tolower()`, `j9_cmdla_toupper()`, `j9_ascii_toupper()`, `j9_cmdla_stricmp()`, `j9_cmdla_strnicmp()` |

This doesn't apply to platform-specific code (e.g. the port and thread libraries).
When unsure whether a function is safe to use, check how it's used elsewhere in OMR:
several existing common-code uses suggest it's portable; a single lone use suggests
it should probably be replaced instead of imitated.

## 24. Warnings and errors

- OMR C/C++ code should compile with **no warnings or errors**.
- Don't paper over a warning with a cast — understand the underlying issue and fix
  it (a cast may still be the right fix, but only once you understand why).
- Watch for errors some compilers won't catch: assigning to an rvalue
  (`(uint32_t *)x = y;`), or shifting past the bit width of a type
  (`1 << 36` is undefined for a 32-bit `int` — use `((uint64_t)1) << 36`).

**Why:** a warning usually signals reliance on implementation-defined behavior, and
a warning on one platform can be a hard error on another.

## 25. Control flow / best practices

- Prefer a single, simple control path per function, generally with a single return
  point (see Return, above).
- Avoid `break`/`continue` in loops when easily avoidable.
- Avoid `goto`, though it's acceptable for error-cleanup paths.
- Prefer breaking complex logic into more, smaller functions over deep nesting.
- Apply all of this with common sense — multiple returns, `break`, `continue`, and
  `goto` are all fine when they're genuinely the clearest option.

## 26. Assertions

- Use assertions liberally: validate function parameters, and check for conditions
  like NULL dereference or division by zero that should be impossible.
- Assertions are for conditions that should be *impossible* — they don't replace
  proper error handling for conditions that can legitimately occur.

**Why:** assertions are cheap, and an assertion failure is far easier to debug than a
crash or silent data corruption.

## 27. Cut and paste / local variable reuse / magic numbers

- If you're copy-pasting a chunk of code, consider factoring it into a shared
  subroutine instead — duplicated code drifts out of sync and bloats the codebase.
- Don't reuse one local variable for unrelated purposes (e.g. one `temp` for three
  different things) — it hurts readability and, contrary to intuition, can even
  produce larger/slower object code.
- Avoid magic numbers. Literal numbers other than -1, 0, 1, 2 should get a symbolic
  name via `#define` or an enum:

```c
/* Best */
enum {
    TOO_TALL = -4,
    MAX_HEIGHT = 7
};
if (height > MAX_HEIGHT) {
    return TOO_TALL;
}
```

## 28. Debugging and function pointers

- Write code with debugging in mind; useful debug code can stay in, guarded by
  `#ifdef`s.
- When a struct holds a function pointer, name the pointer field the same as the
  function it points to (this makes the function easy to search for):

```c
typedef struct OMRInterface {
    FUNCPTR doSomething; /* correct: matches the function name */
} OMRInterface;
```

## 29. Math

- Always consider overflow/underflow; use assertions to rule it out rather than
  hoping it can't happen:

```c
assert(newValue >= oldValue);
uint32_t delta = newValue - oldValue;
```

- Always consider division by zero the same way:

```c
assert(0 != oldValue);
double ratio = (double)newValue / (double)oldValue;
```

- Floating point math is not discouraged.
- Avoid implicit scalar up/down casts — cast explicitly, or change the types so no
  cast is needed:

```c
/* Best: types already match, no cast needed */
uint32_t count = getCount();
uint32_t size = getSize();
uint32_t averageSize = size / count;
```

## 30. C++ namespace-qualified definitions

When defining a C++ function separately from its declaration, use the fully
qualified name (not a nested `namespace { ... }` block) so the definition is easy to
search for:

```cpp
/* Correct */
OMR::Foo::Func(int *)
{
    ...
}

/* Wrong */
namespace OMR {
Foo::Func(int *)
{
    ...
}
}
```

## 31. Platform macros

Standardized macros for checking host platform along three axes — architecture, bit
capacity, and operating system. Combine with `&&`/`||` as needed, following the
condition-formatting rules above:

**Architecture:** `J9ARM` (ARM), `PPC` (IBM Power), `OMRZTPF` (IBM z/TPF), `_X86_`
(x86), `_AMD64_` (x86-64). (s390/z is a documented TODO in the source standard —
check current OMR headers for the up-to-date macro.)

**Bit capacity:** `OMR_ENV_DATA64` (64-bit).

**Operating system:** `AIX`, `LINUX`, `OMR_OS_WINDOWS`, `OSX`, `J9ZOS390`. (Unified
`OMR_OS_xxx` macros for all platforms are a documented future goal, not yet
universal — check current headers.)

```c
/* Correct */
#if defined(LINUX) && !defined(OMRZTPF)
#if defined(OMR_OS_WINDOWS) && defined(OMR_ENV_DATA64)
#if defined(_AMD64_)
```
