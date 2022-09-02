# Grouping Rules <!-- omit in toc -->

You can sort imports into different groups separated by empty lines (configurable), based on the rules defined in `groupRules`.

## Table of Content <!-- omit in toc -->

- [Types of Imports](#types-of-imports)
- [Grouping Rule](#grouping-rule)
  - [flags](#flags)
  - [regex](#regex)
  - [importType](#importtype)
  - [builtin](#builtin)
  - [sortImportsBy](#sortimportsby)
  - [sort](#sort)
  - [subGroups](#subgroups)
- [Abbreviation](#abbreviation)
- [Special Groups](#special-groups)
  - [Fall-back Group](#fall-back-group)
  - [Fall-back Sub-group](#fall-back-sub-group)
  - [Customized Fall-back Group](#customized-fall-back-group)
  - [Fall-back Group for scripts](#fall-back-group-for-scripts)
- [Examples](#examples)
  - [Ex. 1: All in one group](#ex-1-all-in-one-group)
  - [Ex. 2: Custom groups](#ex-2-custom-groups)
  - [Ex. 3: Reorder fall-back group](#ex-3-reorder-fall-back-group)
  - [Ex. 4: Sub-groups](#ex-4-sub-groups)
  - [Ex. 5: Fall-back sub-group](#ex-5-fall-back-sub-group)
  - [Ex. 6: Reorder fall-back sub-group](#ex-6-reorder-fall-back-sub-group)
  - [Ex. 7: Custom groups for scripts](#ex-7-custom-groups-for-scripts)
  - [Ex. 8: Reorder fall-back group for scripts](#ex-8-reorder-fall-back-group-for-scripts)
  - [Ex. 9: Sub-groups for scripts](#ex-9-sub-groups-for-scripts)
  - [Ex. 10: Fall-back sub-group for scripts](#ex-10-fall-back-sub-group-for-scripts)
  - [Ex. 11: Group with custom sorting rules](#ex-11-group-with-custom-sorting-rules)

## Types of Imports

Imports are classified to the following types:

- `scripts`: Script imports, e.g. `import 'some_scripts'`.
- `multiple`: Imports with multiple names, e.g. `import A, {B, C} from 'a'` or `import A, * as B from 'a'`.
- `single`: Imports with single name, e.g. `import A from 'a'` or `import {A} from 'a'`.
- `namespace`: Namespace imports, e.g. `import * as A from 'a'`.
- `named`: All `multiple`, `single` and `namespace` combined.
- `all`: All `scripts` and `named` combined.

_Notes:_

- _The classification is compatible with [ESLint sort-imports](https://eslint.org/docs/rules/sort-imports#membersyntaxsortorder) intentionally, so the results can comply with its rules._

## Grouping Rule

A grouping rule consists of the following fields:

### flags

Can be any of the above import types, or an array of them, or `undefined`.

If `flags` is single type or an array of types, this group will accepts imports only of that type(s), subject to other conditions.

If `flags` is `undefined`, then it'll be inferred from the parent and sub-groups.

_Notes:_

- _Script imports will always be in front of other types of imports by default, unless explicitly defined in sub-groups._

### regex

Can be any string or `undefined`.

This is the regular expression pattern to match import paths to determine if an import falls into this group.

It can be `undefined` if you don't want to repeat all patterns already defined in `subGroups`, i.e. imports matching one of `subGroups` will fall into this group automatically.

### importType

Can be a boolean or `undefined`.

This value decides whether the group accepts `import` or `import type` declarations.

If it's _true_, the group accepts only `import type` declarations.

If it's _false_, the group accepts only `import` declarations.

If it's `undefined`, the group accepts both.

### builtin

Can be a boolean or `undefined`.

This value decides whether the group accepts NodeJS builtin module imports.

If it's _true_, the group accepts only builtin module imports.

If it's _false_, the group accepts only non-builtin module imports.

If it's `undefined`, the group accepts both.

### sortImportsBy

Can be `"paths"` or `"names"` or `undefined`.

This defines the way to sort import statements inside the group.

If it's `undefined`, this group will use its parent group's value, or the global `sortImportsBy` option.

If it's `"paths"`, the import statements will be sorted by their paths, e.g.:

```ts
import B from "a";
import A from "b";
```

The `sort.paths` option will be used to compare the paths.

If it's `"names"`, the import statements will be sorted by its first name, e.g.:

```ts
import A from "b";
import B from "a";
```

The `sort.names` option will be used to compare the names.

_Notes:_

- _Script imports will NOT be sorted regardless of `sortImportsBy`._

### sort

Can be [SortRules](Sorting-Rules), `"none"` or `undefined`.

This defines the sorting rules for import paths and names within the group.

If it's `"none"`, it equals to `{ "paths": "none", "names": "none" }`, i.e. neither `paths` nor `names` will be sorted in this group.

If it's `undefined`, this group will inherit sorting rules from its parent group, or the global `sortRules` setting.

_Notes:_

- _Script imports will NOT be sorted regardless of `sort` or global `sortRules`._

### subGroups

Can be an array of grouping rules or `undefined`.

This defines sub-groups as well as their sorting order. Please note there are NO blank lines between sub-groups.

It can be `undefined` if you don't need sub-groups.

You can define `subGroups` for script imports and that's the only way to re-order them. For example,

```json
{
  "groupRules": [{"flags": "script", "subGroups": ["^b", "^a"]}]
}
```

Will produce:

```ts
import 'b'; // Sub-group "^b"
import 'a'; // Sub-group "^a"
```

## Abbreviation

A grouping rule with only `regex` can be written as a string, e.g.:

```json
"groupRules": ["abc"]
```

is equal to

```json
"groupRules": [{ "regex": "abc" }]
```

A grouping rule with only `subGroups` can be written as an array, e.g.:

```json
"groupRules": [["a", "b", "c"]]
```

is equal to

```json
"groupRules": [{ "subGroups": ["a", "b", "c"] }]
```

## Special Groups

### Fall-back Group

When neither `regex` nor `subGroups` is defined, a group is a fall-back group. It exists even if you don't define it explicitly in your `groupRules`, and is at the end by default. E.g.

```json
"groupRules": ["abc"]
```

is the same as

```json
"groupRules": ["abc", {}]
```

When `{}` appears on top level, it accepts only _named_ imports that don't match any other groups. E.g.

```json
"groupRules": ["^a", {}, "^b"]
```

means that:

- Named imports with path starting with `'a'` belong to the _first_ group.
- Named imports with path starting with `'b'` belong to the _third_ group.
- Any other named imports belong to the _second_ group.

### Fall-back Sub-group

If both `regex` and `subGroups` are defined in a group, it's possible that some imports match `regex` but none of the `subGroups`. In that case, a fall-back sub-group will be created. E.g.

```json
"groupRules": [{ "regex": "^[ab]", "subGroups": ["^a"] }]
```

is equal to

```json
"groupRules": [{ "regex": "^[ab]", "subGroups": ["^a", {}] }]
```

When `{}` appears in `subGroups`, it accepts imports falling into the parent group but none of the rest sub-groups. E.g.

```json
"groupRules": [{ "regex": "^[abc]", "subGroups": ["^a", {}, "^b"] }]
```

means that:

- Imports with path starting with `'a'` are at the _beginning_.
- Imports with path starting with `'b'` are at the _end_.
- Any other imports (within the group) are in the _middle_.

### Customized Fall-back Group

There is a special case when `regex` is `undefined` and `subGroups` contains `{}`, e.g.:

```json
"groupRules": [["^a", {}, "^b"]]
```

equals to

```json
"groupRules": [{ "subGroups": ["^a", {}, "^b"] }]
```

It's still a top level fall-back group but the order of imports is adjusted by `subGroups`.

When there are multiple top level fall-back groups, the first one will win. Similarly, if there are multiple fall-back sub-groups within a group, the first one wins.

### Fall-back Group for scripts

`{ "flags": "scripts" }`

This fall-back group accepts only script imports that don't fall into any other groups. It's at the beginning by default. E.g.:

```json
"groupRules": [{ "flags": "scripts", "regex": "^a" }]
```

is the same as

```json
"groupRules": [{ "flags": "scripts" }, { "flags": "scripts", "regex": "^a" }]
```

which means:

- All script imports starting with `a` belong to the _second_ group.
- Any other script imports belong to the _first_ group.

Also a fall-back sub-group is implicitly created in the following example and it's at the _beginning_:

```json
"groupRules": [{ "flags": "scripts", "regex": "^[ab]", "subGroups": ["^a"] }]
```

is the same as

```json
"groupRules": [{ "flags": "scripts", "regex": "^[ab]", "subGroups": [{}, "^a"] }]
```

_Note: A sub-group inherits `flags` from its parent if `flags` is `undefined`._

## Examples

### Ex. 1: All in one group

```js
"groupRules": []  // or null
```

### Ex. 2: Custom groups

```js
"groupRules": ["^a", "^b"]
```

Will produce:

```typescript
import A from "axx"; // Group "^a"

import B from "bxx"; // Group "^b"

import X from "xxx"; // Fall-back group
```

_Note:_

- _Fall-back group is at the end by default._

### Ex. 3: Reorder fall-back group

```json
"groupRules": ["^a", {}, "^b"]
```

Will produce:

```typescript
import A from "axx"; // Group "^a"

import X from "xxx"; // Fall-back group

import B from "bxx"; // Group "^b"
```

### Ex. 4: Sub-groups

You can adjust the order of imports within a group via sub-groups.

```json
"groupRules": [["^b", "^a"], "^c"]
```

Will produce:

```typescript
// Group ["^b", "^a"]
import B from "bxx"; // Sub-group "^b"
import A from "axx"; // Sub-group "^a"

import C from "cxx"; // Group "^c"

import X from "xxx"; // Fall-back group
```

### Ex. 5: Fall-back sub-group

```json
"groupRules": [
  { "regex": "^[ab]", "subGroups":["^b"] },
]
```

Will produce:

```typescript
// Group "^[ab]"
import B from "bxx"; // Sub-group "^b"
import A from "axx"; // Fall-back sub-group

import X from "xxx"; // Fall-back group
```

_Note:_

- _Fall-back sub-group is at the end of the parent group by default._
- _Fall-back group is at the end by default._

### Ex. 6: Reorder fall-back sub-group

```json
"groupRules": [
  { "regex": "^[abc]", "subGroups":["^a", {}, "^b"] },
]
```

Will produce:

```typescript
// Group "^[abc]"
import A from "axx"; // Sub-group "^a"
import C from "cxx"; // Fall-back sub-group
import B from "bxx"; // Sub-group "^b"

import X from "xxx"; // Fall-back group
```

_Note:_

- _Fall-back group is at the end by default._

### Ex. 7: Custom groups for scripts

```json
"groupRules": [
  { "flags": "scripts", "regex": "^b" },
  { "flags": "scripts", "regex": "^a" }
]
```

Will produce:

```typescript
import "xxx"; // Fall-back group

import "bxx"; // Group "^b"

import "axx"; // Group "^a"
```

_Note: Fall-back group for scripts is at the beginning by default._

### Ex. 8: Reorder fall-back group for scripts

```json
"groupRules": [
  { "flags": "scripts", "regex": "^b" },
  { "flags": "scripts" },
  { "flags": "scripts", "regex": "^a" }
]
```

Will produce:

```typescript
import "bxx"; // Group "^b"

import "xxx"; // Fall-back group

import "axx"; // Group "^a"
```

### Ex. 9: Sub-groups for scripts

```json
"groupRules": [
  { "flags": "scripts", "subGroups":["^b", "^a"] },
  { "flags": "scripts", "regex": "^c" }
]
```

Will produce:

```typescript
// Group ["^b", "^a"]
import "bxx"; // Sub-group "^b"
import "axx"; // Sub-group "^a"

import "cxx"; // Group "^c"
```

### Ex. 10: Fall-back sub-group for scripts

```json
"groupRules": [
  { "flags": "scripts", "regex": "^[ab]", "subGroups":["^a"] },
]
```

Will produce:

```typescript
import "xxx"; // Fall-back group for scripts

// Group "^[ab]"
import "bxx"; // Fall-back sub-group for scripts
import "axx"; // Sub-group "^a"
```

_Notes:_

- _Fall-back group for scripts is at the beginning by default._
- _Fall-back sub-group for scripts is at the beginning of the parent group by default._

### Ex. 11: Group with custom sorting rules

```json
"sortRules": { "name": ["az", "AZ"] },
"groupRules": [
  { "regex": "^a", "sort": { "names": ["AZ", "az"] } },
]
```

Will produce:

```ts
import { A, a } from "a"; // Group "^a" with sorting rule ["AZ", "az"] for names

import { b, B } from "b"; // Fall-back group with sorting rule ["az", "AZ"] for names
```
