# ESLint Compatibility <!-- omit in toc -->

## Table of contents <!-- omit in toc -->

- [Introduction](#introduction)
- [sort-imports](#sort-imports)
  - [`ignoreDeclarationSort` and `ignoreMemberSort`](#ignoredeclarationsort-and-ignoremembersort)
  - [`allowSeparatedGroups` and `memberSyntaxSortOrder`](#allowseparatedgroups-and-membersyntaxsortorder)
    - [`memberSyntaxSortOrder` Translation](#membersyntaxsortorder-translation)
  - [`ignoreCase`](#ignorecase)
- [max-len](#max-len)
- [indent](#indent)
- [eol-last](#eol-last)
- [semi](#semi)
- [comma-dangle](#comma-dangle)
- [object-curly-spacing](#object-curly-spacing)
- [import/newline-after-import](#importnewline-after-import)
- [import/no-useless-path-segments](#importno-useless-path-segments)
- [Ignore Rules](#ignore-rules)
- [Limitations](#limitations)

## Introduction

When formatting a source file, [formatSourceFromFile](../blob/main/docs/README.md#formatsourcefromfile) will try to search for [ESLint config](https://eslint.org/docs/user-guide/configuring/) and automatically adjust the result to follow the rules. This is done by translating relevant rules and merging them into the base [Configuration](../blob/main/docs/interfaces/Configuration.md) provided in parameters.

Currently, the supported rules are:

- [sort-imports](https://eslint.org/docs/rules/sort-imports)
- [max-len](https://eslint.org/docs/rules/max-len)
- [indent](https://eslint.org/docs/rules/indent) and [@typescript-eslint/indent](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/indent.md)
- [semi](https://eslint.org/docs/rules/semi) and [@typescript-eslint/semi](https://github.com/typescript-eslint/typescript-eslint/blob/main/packages/eslint-plugin/docs/rules/semi.md)
- [comma-dangle](https://eslint.org/docs/rules/comma-dangle) and [@typescript-eslint/comma-dangle](https://github.com/typescript-eslint/typescript-eslint/blob/main/packages/eslint-plugin/docs/rules/comma-dangle.md)
- [import/newline-after-import](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/newline-after-import.md)
- [import/no-useless-path-segments](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/no-useless-path-segments.md)

For them to work, you need to ensure that:

- ESLint is installed and properly configured.
- The file to format is not ignored/excluded by ESLint or the base [Configuration](../blob/main/docs/interfaces/Configuration.md) provided in parameters.
- The ESLint rules are in effect, i.e. either `"warn"` or `"error"` level.

_Note: It's ok that ESLint is not found so this feature is off without any impact._

The ESLint rules might conflict with the base [Configuration](../blob/main/docs/interfaces/Configuration.md). In this case, ESLint rules will win to avoid lint errors.

Here is how ESLint rule options are translated and merged to [Configuration](../blob/main/docs/interfaces/Configuration.md).

## sort-imports

[Rule details](https://eslint.org/docs/rules/sort-imports#rule-details):

> This rule checks all import declarations and verifies that all imports are first sorted by the used member syntax and then alphabetically by the first member or alias name.

### `ignoreDeclarationSort` and `ignoreMemberSort`

If `ignoreDeclarationSort` is `false`, imports will be grouped and sorted based on `allowSeparatedGroups` and `memberSyntaxSortOrder` options. The groups and sub-groups from the base [Configuration](../blob/main/docs/interfaces/Configuration.md) might be disregarded in some situations as described in the next section.

If either `ignoreMemberSort` or `ignoreDeclarationSort` is `false`, binding names within an import will be sorted complying to ESLint and based on `ignoreCase`, which means the global `sortRules.names` and all groups' `sort.names` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md) will be disregarded.

If both `ignoreMemberSort` and `ignoreDeclarationSort` are `true`, no changes to the base [Configuration](../blob/main/docs/interfaces/Configuration.md).

### `allowSeparatedGroups` and `memberSyntaxSortOrder`

If `allowSeparatedGroups` is `false`, all imports will be grouped by `memberSyntaxSortOrder` instead of `groupRules` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md), and then sorted by the first binding names or alias regardless of `sortImportsBy` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md).

For example,

_import-sorter.json_:

```json
{
  "groupRules": ["^a", "^b"]
}
```

Without ESLint sort-imports rules, imports would be formatted as follows:

```ts
// Group "^a"
import A from "a";
import { B, C } from "ab";

// Group "^b"
import { D, E } from "b";
```

When configuring ESLint with:

_.eslintrc.json_:

```json
{
  "rules": {
    "sort-imports": [
      "warn",
      {
        "allowSeparatedGroups": false,
        "memberSyntaxSortOrder": ["none", "all", "multiple", "single"]
      }
    ]
  }
}
```

The result would be:

```ts
// Group "multiple"
import { B, C } from "ab";
import { D, E } from "b";

// Group "single"
import A from "a";
```

If `allowSeparatedGroups` is `true`, imports will still be grouped by `groupRules` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md), but sub-grouped by `memberSyntaxSortOrder` instead of `subGroups` , and then sorted by the first binding names or alias regardless of `sortImportsBy` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md).

For example,

_import-sorter.json_:

```json
{
  "groupRules": [["^a", "^b"]]
}
```

Without ESLint sort-import rules, imports would be formatted as:

```ts
// Group ["^a", "^b"]
import A from "a"; // Sub-group "^a"
import { B, C } from "ab";
import { D, E } from "b"; // Sub-group "^b"
```

When configuring ESLint with:

_.eslintrc.json_:

```json
{
  "rules": {
    "sort-imports": [
      "warn",
      {
        "allowSeparatedGroups": true,
        "memberSyntaxSortOrder": ["none", "all", "multiple", "single"]
      }
    ]
  }
}
```

The result would be:

```ts
// Group ["^a", "^b"]
import { B, C } from "ab"; // Sub-group "multiple"
import { D, E } from "b";
import A from "a"; // Sub-group "single"
```

#### `memberSyntaxSortOrder` Translation

The translation from a `memberSyntaxSortOrder` item to a group/sub-group is as follows:

- `"none"` to `{"flags": "scripts"}`, which accepts all script imports;
- `"all"` to `{"flags": "namespace"}`, which accepts all namespace imports;
- `"multiple"` to `{"flags": "multiple"}`, which accepts all imports with multiple names, e.g.:

  ```ts
  import { A, B } from "a";
  import C, { D } from "b";
  import E, * as F from "c";
  ```

- `"single"` to `{"flags": "single"}`, which accepts all imports with single name, e.g.:

  ```ts
  import A from "a";
  import { B } from "b";
  ```

### `ignoreCase`

If `false`, the global `sortRules.names` and all groups' `sort.names` will be replaced with `["AZ", "_", "az"]`.

If `true`, the global `sortRules.names` and all groups' `sort.names` will be replaced with `["_", "aA"]`.

For example,

_import-sorter.json_:

```json
{
  "sortRules": {
    "names": ["az", "_", "AZ"]
  }
}
```

```ts
// "sort-imports": "off"
import { a, _, A } from "x";

// "sort-imports": ["warn", { "ignoreCase": false }]
import { A, _, a } from "x";

// "sort-imports": ["warn", { "ignoreCase": true }]
import { _, a, A } from "x";
```

## max-len

[Rule details](https://eslint.org/docs/rules/max-len)

> This rule enforces a maximum line length to increase code readability and maintainability.

If on, this rule affects the following options from [Configuration](../blob/main/docs/interfaces/Configuration.md):

- `maxLineLength` will be set to [code](https://eslint.org/docs/rules/max-len#code) (default _80_).
- `wrappingStyle.ignoreComments` will be _true_ if either [ignoreComments](https://eslint.org/docs/rules/max-len#ignorecomments) or [ignoreTrailingComments](https://eslint.org/docs/rules/max-len#ignoretrailingcomments) is _true_ (Both default to _false_).
  - Except when `wrappingStyle` is _prettier_, in which case [ignoreComments](https://eslint.org/docs/rules/max-len#ignorecomments) and [ignoreTrailingComments](https://eslint.org/docs/rules/max-len#ignoretrailingcomments) will be both ignored.

In addition, [tabWidth](https://eslint.org/docs/rules/max-len#tabwidth) (default _4_) will be considered when calculating line length if `tabType` in [Configuration](../blob/main/docs/interfaces/Configuration.md) is _tab_.

Other fields from the rule are ignored.

## indent

[Rule details](https://eslint.org/docs/rules/indent)

> This rule enforces a consistent indentation style.

If enabled, the 2nd option (_"tab"_ or a number) will impact `tabType` and `tabSize` in [Configuration](../blob/main/docs/interfaces/Configuration.md).

The 3rd option is ignored even though there is an [ImportDeclaration](https://eslint.org/docs/rules/indent#importdeclaration) field inside, because the use cases that it's not the default (1) are too rare.

[@typescript-eslint/indent](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/indent.md) is also supported in the same way.

## eol-last

[Rule details](https://eslint.org/docs/rules/eol-last)

> This rule enforces at least one newline (or absence thereof) at the end of non-empty files.

When the rule is enabled, `insertFinalNewline` from [Configuration](../blob/main/docs/interfaces/Configuration.md) will be overridden:

- When the option is `"never"`, `insertFinalNewline` will be _false_.
- Otherwise, `insertFinalNewline` will be _true_.

_Notes:_

- `"unix"`, `"windows"` and `"always"` options are indistinguishable.

## semi

[Rule details](https://eslint.org/docs/rules/semi)

> This rule enforces consistent use of semicolons.

When the rule is enabled, `hasSemicolon` from [Configuration](../blob/main/docs/interfaces/Configuration.md#hassemicolon) will be overridden:

- When the option is `"always"`, `hasSemicolon` will be _true_.
- Otherwise, `hasSemicolon` will be _false_.

[@typescript-eslint/semi](https://github.com/typescript-eslint/typescript-eslint/blob/main/packages/eslint-plugin/docs/rules/semi.md) is also supported in the same way.

_Notes:_

- The object option is ignored.

## comma-dangle

[Rule details](https://eslint.org/docs/rules/comma-dangle)

> This rule enforces consistent use of trailing commas in object and array literals.

When the rule is enabled, `trailingComma` from [Configuration](../blob/main/docs/interfaces/Configuration.md#trailingComma) will be overridden:

- When the option is `"never"`, `trailingComma` will be _none_.
- When the option is `"always"`, `trailingComma` will be _always_.
- When the option is `"always-multiline"`, `"only-multiline"` or `"ignore"`, `trailingComma` will be _multiLine_.
- When the option is an object, only `imports` is considered:
  - When `imports` is `"never"`, `trailingComma` will be _none_.
  - When `imports` is `"always"`, `trailingComma` will be _always_.
  - When `imports` is `"always-multiline"`, `"only-multiline"` or `"ignore"`, `trailingComma` will be _multiLine_.

[@typescript-eslint/comma-dangle](https://github.com/typescript-eslint/typescript-eslint/blob/main/packages/eslint-plugin/docs/rules/comma-dangle.md) is also supported in the same way.

_Notes:_

- `exports` in the option object is ignored.

## object-curly-spacing

[Rule details](https://eslint.org/docs/rules/object-curly-spacing)

> Enforces consistent spacing inside braces.

If enabled, `bracketSpacing` from [Configuration](../blob/main/docs/interfaces/Configuration.md#bracketSpacing) will be overridden:

- When the string option is `"never"`, `bracketSpacing` will be _false_.
- When the string option is `"always"`, `bracketSpacing` will be _true_.

[@typescript-eslint/object-curly-spacing](https://github.com/typescript-eslint/typescript-eslint/blob/main/packages/eslint-plugin/docs/rules/object-curly-spacing.md) is also supported in the same way.

_Notes:_

- The object option is ignored.

## import/newline-after-import

[Rule details](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/newline-after-import.md):

> Enforces having one or more empty lines after the last top-level import statement or require call.

If enabled, the number of empty lines after the last import declaration will be defined by its `count` option instead of `emptyLinesAfterAllImports` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md).

For example,

_import-sorter.json_:

```json
{
  "emptyLinesAfterAllImports": 1
}
```

```ts
// "import/newline-after-import": "off"
import A from "a";

const a = new A();


// "import/newline-after-import": ["error", { "count": 2 }]
import A from "a";


const a = new A();
```

## import/no-useless-path-segments

[Rule details](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/no-useless-path-segments.md):

> Use this rule to prevent unnecessary path segments in import and require statements.

When enabled, useless ending slash (`/`) will be removed when normalizing import and export paths, regardless of `removeLastSlashInPath` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md).

If [noUselessIndex](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/no-useless-path-segments.md#nouselessindex) is set to `true`, useless ending `index` (and `index.js[x]/ts[x]`) will also be removed, regardless of `removeLastIndexInPath` from the base [Configuration](../blob/main/docs/interfaces/Configuration.md).

For example:

_import-sorter.json_:

```json
{
  "removeLastSlashInPath": false,
  "removeLastIndexInPath": false
}
```

```ts
// "import/no-useless-path-segments": "off"
import "a/b/";
import A from "./";
import B from "../";
import { C } from "./c/index";

// "import/no-useless-path-segments": ["error", { "noUselessIndex": false }]
import "a/b";
import A from ".";
import B from "..";
import { C } from "./c/index";

// "import/no-useless-path-segments": ["error", { "noUselessIndex": true }]
import "a/b";
import A from ".";
import B from "..";
import { C } from "./c";
```

_Notes_:

- _CommonJS imports are NOT supported regardless of [commonjs](https://github.com/benmosher/eslint-plugin-import/blob/master/docs/rules/no-useless-path-segments.md#commonjs) option._

## Ignore Rules

Sometimes you may want to ignore some or all ESLint rules. You can achieve that via [ignoreESLintRules](../blob/main/docs/interfaces/Configuration.md#ignoreESLintRules). It accepts one or more regular expresses and matches rule names against them.

For example, to ignore all ESLint rules:

_import_sorter.json:_

```json
{
  "ignoreESLintRules": ".*"
}
```

Or to ignore [indent](https://eslint.org/docs/rules/indent), [@typescript-eslint/indent](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/indent.md) and [sort-imports](https://eslint.org/docs/rules/sort-imports) rules:

_import_sorter.json:_

```json
{
  "ignoreESLintRules": ["indent$", "^sort-imports$"]
}
```

## Limitations

Currently, the inline [ESLint disable/enable comments](https://eslint.org/docs/user-guide/configuring#disabling-rules-with-inline-comments) are not recognized, while [ignored files and directories](https://eslint.org/docs/user-guide/configuring#ignoring-files-and-directories) are properly handled.
