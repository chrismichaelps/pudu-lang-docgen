---
type: module
path: "@root/src/PuduLangDocgen/Api/Model.pudu"
fidelity: Active
grammar: "[[grammar/pudu]]"
depth_status: SHALLOW
tags: [module, shallow]
---

# PuduLangDocgen.Api.Model

> /** @Docgen.Api.Model — declarations of Pudu modules as documented reference items */

## Purpose

The declaration records extracted from a module: parameters, members (functions, types,
constants, fields, variants, methods), trait implementations, and units, plus the helpers that
split documentation into summary and remarks.

## Interface

### Signatures

```pudu
export type Attribute = { name: Str, arguments: Array[Str] }
export type TagKind = ParamTag | ReturnsTag | FieldTag
export type Tags = { prose: Str, params: Array[(Str, Str)], returns: Str, fields: Array[(Str, Str)] }
export type Parameter = { name: Str, kind: Str }
export type Member = {
  uid: Str,
  name: Str,
  kind: Str,
  signature: Str,
  doc: Str,
  line: Int,
  exported: Bool,
  parameters: Array[Parameter],
  returns: Str,
  members: Array[Member],
  attributes: Array[Attribute]
}
export type Implementation = { contract: Str, target: Str, line: Int, methods: Array[Member] }
export type Unit = {
  uid: Str,
  path: Str,
  doc: Str,
  line: Int,
  attributes: Array[Attribute],
  imports: Array[(Str, Str)],
  members: Array[Member],
  implementations: Array[Implementation]
}
export fn isType(kind: Str) -> Bool
export fn tags(doc: Str) -> Tags
export fn described(pairs: &Array[(Str, Str)], name: Str) -> Str
export fn summary(doc: Str) -> Str
export fn remarks(doc: Str) -> Str
```

### Linkage

- **Requires:** nothing inside the package
- **Consumed by:** [[src/PuduLangDocgen/Api/Catalog]] · [[src/PuduLangDocgen/Api/Export]] · [[src/PuduLangDocgen/Api/Lifecycle]] · [[src/PuduLangDocgen/Api/Pages]] · [[src/PuduLangDocgen/Api/Parser]] · [[src/PuduLangDocgen/Api/Signature]] · [[src/PuduLangDocgen/Build]] · [[src/PuduLangDocgen/Build/Overwrite]] · [[src/PuduLangDocgen/Docset]] · [[test/PuduLangDocgen/ApiExportTest]] · [[test/PuduLangDocgen/ApiLifecycleTest]] · [[test/PuduLangDocgen/ApiTest]]

## Algorithm

- `Attribute` — An attribute written above a declaration: its name and its argument texts with quotes removed. Attributes are kept on the member, unit, or method they precede.
- `TagKind` — What a documentation tag line describes: a parameter, a return, or a record field. The tag words `@param`, `@returns`, `@return`, and `@field` map to these kinds through a const table.
- `Tags` — Documentation split into its prose and the descriptions its tag lines give, keyed by parameter and field name, with one return description.
- `isType` — Whether a member kind names a type-like declaration with a page of its own.
- `tags` — Splits documentation into prose and tag descriptions. A tag line runs until a blank line or the next tag line; continuation lines join with single spaces. Tag lines never reach the prose.
- `described` — The description given for a name, or empty text when none is given.
- `summary` — The first paragraph of the prose, so tag lines never leak into summary tables.
- `remarks` — Documentation after its first paragraph.

## Negative Logic (Prohibited Paths)

- Do not render anything here; pages come from [[src/PuduLangDocgen/Api/Pages]].

## Edge Cases

- Documentation with no blank line is all summary and no remarks.

## Depth

SHALLOW by design: the shared vocabulary of the Api folder.

## Grill Log

- Q: Store lifecycle attributes as text or as parsed values? A: Name plus argument texts, so the reference shows exactly what the source wrote and [[src/PuduLangDocgen/Api/Lifecycle]] decides what each one means. Rejected: a parsed lifecycle record here, which would couple the shared vocabulary to one attribute set.
- Q: Separate records per member kind? A: One `Member` with a `kind`, so filters and layouts treat kinds uniformly. Rejected: a union that every consumer must match exhaustively.
- Q: Why split tags in the model rather than in rendering? A: One parse feeds summaries, parameter lists, return and field tables, so every consumer reads the same descriptions and no page repeats the tag grammar. Rejected: leaving tag lines in prose, where they rendered as unresolved references.

## Referenced by

[[src/PuduLangDocgen/Api/_MOC]] · [[src/PuduLangDocgen/Api/Catalog]] · [[src/PuduLangDocgen/Api/Export]] · [[src/PuduLangDocgen/Api/Lifecycle]] · [[src/PuduLangDocgen/Api/Pages]] · [[src/PuduLangDocgen/Api/Parser]] · [[src/PuduLangDocgen/Api/Signature]] · [[src/PuduLangDocgen/Build]] · [[src/PuduLangDocgen/Build/Overwrite]] · [[src/PuduLangDocgen/Docset]]
