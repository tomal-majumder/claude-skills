---
name: omr-coding-standard
description: Enforces the OMR/OpenJ9 C and C++ Coding Standard when writing, editing, or reviewing C or C++ code, and applies its transferable subset as guidance for Java code in the same codebase (e.g. OpenJ9's JCL). Use for writing new C/C++/Java code, editing existing code, reviewing code for style issues, or when OMR, OpenJ9, or "the coding standard" is mentioned — even without naming it explicitly. Covers brace style (OTBS), tab indentation, switch formatting, condition formatting (rvalue-on-left), parameter passing, macro hygiene, header guards/include ordering, const-correctness, C++ class layout, naming conventions, fixed-width types, banned stdlib functions, comment/Doxygen formatting, and — for Java — naming, switch/default, magic numbers, comments, control flow, and assertions. Check this before producing or judging C/C++/Java code in this codebase.
---

# OMR / OpenJ9 C and C++ Coding Standard

This skill applies the eclipse-omr C/C++ coding standard. The full rule set,
with rationale and correct/wrong examples for every rule, lives in
`references/coding-standard.md` — read it before writing or reviewing code, since
the specifics (brace placement, condition ordering, naming conventions, banned
functions, etc.) are easy to get subtly wrong from memory alone.

## Core principles (keep these in mind throughout)

- Readability over cleverness — a little extra typing is worth it if the result is
  easier to read.
- One thing per line.
- Comments explain *why*, not *how* — well-written code shouldn't need comments to
  explain its mechanics.
- Portability matters — avoid bleeding-edge language features.
- Rules were made to be broken with genuine common sense, but "I disagree with the
  standard" isn't common sense — when in doubt, follow the standard.

## Writing new C/C++ code

1. Read `references/coding-standard.md` fully before generating code of any real
   size — many rules interact (e.g. brace style + control flow + naming), and
   partial recall tends to produce code that's right on the rules you remember and
   wrong on the ones you don't.
2. Write the code following the standard directly — don't write it first and
   reformat after.
3. Give extra attention to the rules that are easy to default away from because
   they're less common in typical C/C++ style guides:
   - rvalue-on-the-left comparisons (`0 == value`, not `value == 0`)
   - pass-by-address instead of C++ references
   - fixed-width types (`uint32_t`, not `int`)
   - `/* */` comments instead of `//`, even in C++
   - a `default:` label (with an assertion) in every `switch`
   - member variables prefixed with `_`
   - Doxygen comments on non-static function declarations, living in the header
4. If a rule is ambiguous for the situation at hand, or a reasonable exception
   applies (see "Applying the rules" in the reference), say so briefly rather than
   silently picking one interpretation.

## Reviewing / critiquing existing C/C++ code

1. Read `references/coding-standard.md` first.
2. Go through the code and identify concrete violations — cite the specific rule
   from the standard (e.g. "Brace style", "Naming conventions — Variables") rather
   than giving vague style feedback.
3. Report findings in this format, ordered by location in the file (top to bottom):

   ```
   Line <N> — <short rule name>
   Current:  <the offending code, or a short paraphrase of it>
   Should be: <the corrected form>
   Why: <one line — only if the reason isn't obvious from the rule name>
   ```

4. Group truly repetitive violations (e.g. tabs vs. spaces used inconsistently
   throughout) into a single note rather than listing every line — call out the
   pattern and give a couple of representative examples.
5. If asked to fix the code rather than just review it, apply the fixes directly
   and summarize what changed, grouped by rule.
6. Don't invent violations for style choices the standard doesn't actually cover —
   only flag what's traceable to a specific rule in the reference.

## Java code

The coding standard itself is written for C/C++ — most of its rules (macros, header
guards, pointer-passing, fixed-width types, tabs, banning `//`) don't apply to Java,
and a few are the *opposite* of normal Java style. For Java code in the same
codebase (e.g. OpenJ9's JCL or other Java-side sources), read
`references/java-guidance.md` instead. It covers only the subset of principles that
genuinely generalize — naming casing, `switch`/`default` hygiene, magic numbers,
comment style, control-flow readability, and assertion use — and explicitly calls
out which C/C++ rules do *not* carry over. It's guidance, not an authoritative style
guide: if the user can point to the project's actual Java style guide, prefer that.

## Scope note

This is the OMR/OpenJ9 project's own standard, not a universal C/C++ style guide —
some of its choices (e.g. banning C++ references, banning `//` comments, requiring
`_`-prefixed member variables) are deliberate project-specific decisions with
rationale documented in the reference. If the user is clearly not working in an
OMR/OpenJ9-derived codebase and just wants general good C/C++ style, it's still fine
to apply this standard (it's a solid, well-reasoned one) — but mention that it's the
OMR standard specifically, so the user can tell you if their project's conventions
differ.
