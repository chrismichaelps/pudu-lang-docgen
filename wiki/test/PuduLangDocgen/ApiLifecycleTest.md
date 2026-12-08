---
type: test
path: "@root/test/PuduLangDocgen/ApiLifecycleTest.pudu"
grammar: "[[grammar/pudu]]"
tags: [test]
---

# ApiLifecycleTest

> /** @Docgen.Api.LifecycleTests — lifecycle attributes keep their documentation and show as badges and notices */

## Purpose

Checks the lifecycle contracts of [[src/PuduLangDocgen/Api/Lifecycle]] and the reference page
output of [[src/PuduLangDocgen/Api/Pages]] for a module whose declarations carry every lifecycle
attribute. Parsing is checked through [[src/PuduLangDocgen/Api/Parser]] so a failure names the
broken promise.

## Interface

```pudu
fn main() -> Int
```

`pudu test test` runs it with the other suites; it answers nonzero when any check fails and prints each failure.

## Contracts

- documentation survives the attributes under it
- attributes keep their order and drop quotes
- a constant's value stops at the next attribute
- an undocumented declaration keeps its attribute
- module attributes
- module documentation
- method attributes
- method documentation
- stable by default
- deprecated
- feature gated
- a deprecation outranks a later feature gate
- since text prefers the stabilizing version
- no version, no since text
- deprecation notice
- feature gate notice
- stable declarations raise no notice
- module heading shows its badge and version
- deprecation warning callout
- unstable callout
- summary table shows descriptions
- stable rows carry no badge

## Negative Logic (Prohibited Paths)

- Do not test private helpers; mutation testing measures the public surface.
- Do not accept a changed expected badge markup without reading the semantic difference.

## Grill Log

- Q: Assert the whole module page? A: Assert the badge, callout, and summary-row markup each lifecycle state promises. Rejected: a page snapshot that hides which lifecycle change mattered.

## Referenced by

[[test/_MOC]] · [[src/PuduLangDocgen/Api/Lifecycle]] · [[src/PuduLangDocgen/Api/Pages]]
