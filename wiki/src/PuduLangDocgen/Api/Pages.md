---
type: module
path: "@root/src/PuduLangDocgen/Api/Pages.pudu"
fidelity: Active
grammar: "[[grammar/pudu]]"
depth_status: DEEP
tags: [module, deep]
---

# PuduLangDocgen.Api.Pages

> /** @Docgen.Api.Pages — reference pages for modules and the types they declare */

## Purpose

Renders the module page and one page per type: signatures with linked types, summaries,
remarks rendered as Markdown, parameters, fields, variants, methods, implementations, and source
links, laid out according to the member layout. Parameter lists show each parameter's description
beside its type, returns show the return description, and record field tables fall back to
`@field` descriptions when a field has no doc of its own. Module and type prose omit tag lines.
Headings show a stability badge and a "since"
version line; deprecated and unstable declarations get a notice under the heading and in each
member section; summary tables flag rows whose stability is not stable.

## Interface

### Signatures

```pudu
export type Context = { options: Catalog.Options, references: Map[Str, Docgen.Reference], outputs: Map[Str, Str], settings: Phrase.Rendering, units: Array[Model.Unit] }
export fn pages(unit: &Model.Unit, context: &Context) -> (Array[Docgen.Page], Array[Docgen.Diagnostic])
export fn kindName(kind: Str) -> Str
```

### Linkage

- **Requires:** [[src/PuduLangDocgen/Api/Catalog]] · [[src/PuduLangDocgen/Api/Lifecycle]] · [[src/PuduLangDocgen/Api/Model]] · [[src/PuduLangDocgen/Api/Signature]] · [[src/PuduLangDocgen]] · [[src/PuduLangDocgen/Markdown]] · [[src/PuduLangDocgen/Markdown/Phrase]] · [[src/PuduLangDocgen/Paths]]
- **Consumed by:** [[src/PuduLangDocgen/Build]] · [[test/PuduLangDocgen/ApiLifecycleTest]] · [[test/PuduLangDocgen/ApiTest]]

## Algorithm

- `pages` — The module page and one page per type the module declares.
- `kindName` — The display name of a member kind.

## Negative Logic (Prohibited Paths)

- Do not render documentation text as raw HTML; it goes through the Markdown pipeline and sanitizer.
- Do not invent identities; every heading anchor comes from the catalog.

## Edge Cases

- Members on separate pages leave a summary table on the parent page.
- Documentation with `skipMarkup` is escaped text.
- A signature naming an unknown type keeps it as text.
- A deprecated declaration's notice is rendered with the documentation pipeline, so its note and replacement are escaped like any other Markdown.
- A stable declaration gets the stable badge and no notice; its summary table row carries no badge.
- A parameter with no `@param` line shows its type alone; a return with no `@returns` line shows no description.
- A record field with its own doc keeps that doc; the `@field` description is used only when the field has none.

## Depth

DEEP. Takes a unit and a context and hides every layout choice of the reference section.

## Grill Log

- Q: Where does the stability notice sit? A: Under the heading and before the signature, so a reader sees a deprecation before reading the declaration. Rejected: a footer note, which readers scroll past.
- Q: Link types inside signatures? A: Yes, through the registry, so a signature is navigation too. Rejected: plain code blocks.
- Q: Where do parameter and return descriptions sit? A: Beside the parameter's type and under the return type, so a reader sees what each value means at the point they read its type. Rejected: a single prose paragraph listing every tag, which separated each description from the value it explains.

## Referenced by

[[src/PuduLangDocgen/Api/_MOC]] · [[src/PuduLangDocgen/Build]] · [[test/PuduLangDocgen/ApiLifecycleTest]]
