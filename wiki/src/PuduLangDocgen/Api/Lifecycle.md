---
type: module
path: "@root/src/PuduLangDocgen/Api/Lifecycle.pudu"
fidelity: Active
grammar: "[[grammar/pudu]]"
depth_status: MODERATE
tags: [module, moderate]
---

# PuduLangDocgen.Api.Lifecycle

> /** @Docgen.Api.Lifecycle — a declaration's stability read from its lifecycle attributes, and the badges and notices shown for it */

## Purpose

Reads the lifecycle attributes of a declaration (`@since`, `@stabilized`, `@unstable`,
`@deprecated`, `@use_instead`) into one state, then gives the badge, version text, and notice
Markdown that the reference pages show for that state.

## Interface

### Signatures

```pudu
export type Stability = Stable | Unstable | Deprecated
export type State = {
  stability: Stability,
  since: Str,
  stabilized: Str,
  feature: Str,
  deprecatedIn: Str,
  note: Str,
  replacement: Str
}
export type Badge = { label: Str, modifier: Str, notice: Str }
export fn of(attributes: &Array[Model.Attribute]) -> State
export fn badge(stability: Stability) -> Badge
export fn sinceText(state: &State) -> Str
export fn noticeText(state: &State) -> Str
```

### Linkage

- **Requires:** [[src/PuduLangDocgen/Api/Model]]
- **Consumed by:** [[src/PuduLangDocgen/Api/Pages]] · [[test/PuduLangDocgen/ApiLifecycleTest]]

## Algorithm

- `of` — The lifecycle state written by a declaration's attributes. Starts from a settled state and folds each attribute in order.
- `badge` — The badge a stability shows as, read from a constant table keyed by stability.
- `sinceText` — The version text shown beside the badge: the stabilizing version when there is one, otherwise the introducing one, as `since vX`.
- `noticeText` — The notice text of a deprecated or feature-gated declaration, as Markdown; empty for a stable one. A deprecation names its replacement and the version it was deprecated in.

Attribute folding, in order:

| Attribute | Effect on the state |
|-----------|---------------------|
| `@since(v)` | Sets the introducing version |
| `@stabilized(v)` | Sets the stabilizing version |
| `@unstable(feature)` | Sets the feature gate; stability becomes Unstable unless already Deprecated |
| `@deprecated(v, note)` | Sets stability to Deprecated, the deprecation version, and the note |
| `@use_instead(path)` | Sets the replacement path |

A missing argument reads as empty text. Unknown attribute names leave the state unchanged.

## Negative Logic (Prohibited Paths)

- Do not let a feature gate replace a deprecation, whichever attribute comes first.
- Do not invent a stability for an unknown badge key; the fallback is the stable badge.
- Do not render HTML here; the page layer escapes and places the badge and notice text.

## Edge Cases

- A declaration with no lifecycle attributes is stable with no version text and no notice.
- A deprecation with no note reads "This declaration is deprecated." as its reason.
- A feature gate with no stabilizing version shows only the introducing version.

## Depth

MODERATE. Pure functions over a small record; the attribute shapes are fixed by the compiler.

## Grill Log

- Q: Why a constant badge table keyed by the stability union rather than an if-ladder? A: One place per kind. Each stability has one label, one class modifier, and one notice title, so adding a kind means adding one row, and a missing kind shows up as the table's fallback rather than as a silent branch. Rejected: an if-ladder on the string label, which repeats the kind in every branch.
- Q: Why mirror the compiler's attribute shapes exactly, including argument counts? A: The reference shows what the compiler enforces. `@deprecated` takes a version and a note, `@use_instead` takes a path, and the generator reads those same positions, so the page cannot promise a shape the compiler would reject. Rejected: free-form attribute arguments that the generator guesses at.
- Q: What decides when a deprecation and a feature gate both apply? A: A deprecation outranks a feature gate in any attribute order, because a gated declaration that is also deprecated should warn first. Rejected: last attribute wins, which would make the page depend on source order.

## Referenced by

[[src/PuduLangDocgen/Api/_MOC]] · [[src/PuduLangDocgen/Api/Pages]] · [[test/PuduLangDocgen/ApiLifecycleTest]]
