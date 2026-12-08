---
type: module
path: "@root/src/PuduLangDocgen/Api/Parser.pudu"
fidelity: Active
grammar: "[[grammar/pudu]]"
depth_status: DEEP
tags: [module, deep]
---

# PuduLangDocgen.Api.Parser

> /** @Docgen.Api.Parser — module declarations and their documentation read from tokens */

## Purpose

Reads a module's declarations and their documentation from tokens: modules, records, unions,
aliases, traits, implementations, functions, and constants, with export status, line
numbers, and the lifecycle attributes written above each declaration, module, or method.

## Interface

### Signatures

```pudu
export fn parse(path: Str, source: Str) -> Model.Unit
export fn render(tokens: &Array[Lexer.Token], from: Int, to: Int) -> Str
```

### Linkage

- **Requires:** [[src/PuduLangDocgen/Api/Lexer]] · [[src/PuduLangDocgen/Api/Model]]
- **Consumed by:** [[src/PuduLangDocgen/Docset]] · [[test/PuduLangDocgen/ApiExportTest]] · [[test/PuduLangDocgen/ApiLifecycleTest]] · [[test/PuduLangDocgen/ApiTest]] · [[test/PuduLangDocgen/BuildTest]]

## Algorithm

- `parse` — The module declared in a source file at a project-relative path.
- `render` — Tokens joined the way declarations are conventionally written.
- Attributes (private `isAttribute`, `attributeAt`, `unquoted`) — An `@name` or `@name(args)` written above a declaration is read into a `Model.Attribute` and held until the next declaration, method, or module takes it. Quoted arguments lose their quotes. The documentation written above the attribute is kept as the declaration's documentation.

## Negative Logic (Prohibited Paths)

- Do not read function bodies; braces are balanced and skipped.
- Do not stop at the first construct it does not know; it skips to the next declaration.
- Do not drop attributes or let them reset pending documentation; they are read and attached, so lifecycle state stays visible to the reference.
- Do not let an attribute run into a constant's value; an `@` ends the value, so the next attribute is not swallowed.

## Edge Cases

- A file without a `module` line is named after its path.
- Generic parameters and bounds are kept in the signature text.
- A header comment `@Name.Role — text` documents the module with only its text.
- An attribute between a documentation comment and its declaration keeps the documentation attached to that declaration.
- A constant followed directly by an attribute ends its signature before the attribute.

## Depth

DEEP. One call from text to a complete unit; recovery and signature rendering stay inside.

## Grill Log

- Q: Fail on malformed files? A: Recover and publish what was read; the compiler is the place for syntax errors. Rejected: documentation builds broken by a draft file.
- Q: Why attach attributes rather than skip them? A: Skipping reset the pending documentation, so every documented declaration with a lifecycle attribute lost its summary. Attaching keeps the documentation and the stability state together. Rejected: stripping attributes in the lexer, which would hide lifecycle state from the reference.

## Referenced by

[[src/PuduLangDocgen/Api/_MOC]] · [[src/PuduLangDocgen/Docset]] · [[test/PuduLangDocgen/ApiLifecycleTest]]
