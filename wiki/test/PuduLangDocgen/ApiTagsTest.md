---
type: test
path: "@root/test/PuduLangDocgen/ApiTagsTest.pudu"
grammar: "[[grammar/pudu]]"
tags: [test]
---

# ApiTagsTest

> /** @Docgen.Api.TagsTests — documentation tag lines leave the prose and describe their parameters, return, and fields */

## Purpose

Checks the tag contracts of [[src/PuduLangDocgen/Api/Model]] and the rendered output of
[[src/PuduLangDocgen/Api/Pages]] for a module whose function carries `@param` and `@returns` lines
and whose record carries `@field` lines. Parsing is checked directly on the tag splitter so a
failure names the broken promise.

## Interface

```pudu
fn main() -> Int
```

`pudu test test` runs it with the other suites; it answers nonzero when any check fails and prints each failure.

## Contracts

- prose keeps every paragraph and drops tag lines
- parameter descriptions by name, continuation lines joined
- return description
- field descriptions
- a blank line ends a tag
- unknown names describe nothing
- summaries stop before tag lines
- no tag text in the rendered prose
- parameter description beside its type
- return description under its type
- field tags fill the fields table

## Negative Logic (Prohibited Paths)

- Do not test the tag table directly; the contracts are read through the parsed tags and the rendered page.
- Do not accept a changed expected description without reading the semantic difference.

## Grill Log

- Q: Assert the parsed tags or only the rendered page? A: Both. The parsed tags pin the grammar (wrapped lines, blank-line ends), and the page checks show each description lands beside the value it explains. Rejected: a page snapshot alone, which hides whether a tag was dropped or misread.

## Referenced by

[[test/_MOC]] · [[src/PuduLangDocgen/Api/Model]] · [[src/PuduLangDocgen/Api/Pages]]
