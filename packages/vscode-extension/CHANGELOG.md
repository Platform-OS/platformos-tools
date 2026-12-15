## platformos-check-vscode

## 0.4.4

### Patch Changes

- cfc1e18: Dependency and security updates
- Updated dependencies [cfc1e18]
  - @platformos/platformos-check-common@1.2.2
  - @platformos/platformos-language-server-node@0.1.4
  - @platformos/platformos-language-server-common@0.1.4
  - @platformos/platformos-language-server-browser@0.1.4

## 0.4.3

### Patch Changes

- bce5cf5: dependencies updates
- Updated dependencies [bce5cf5]
  - @platformos/liquid-html-parser@0.2.1
  - @platformos/platformos-check-common@1.2.1
  - @platformos/platformos-common@0.2.1
  - @platformos/platformos-language-server-browser@0.1.3
  - @platformos/platformos-language-server-common@0.1.3
  - @platformos/platformos-language-server-node@0.1.3
  - @platformos/prettier-plugin-liquid@0.1.2

## 0.4.2

### Patch Changes

- Updated dependencies [4b8d35d]
  - @platformos/platformos-check-common@1.2.0
  - @platformos/platformos-language-server-common@0.1.2
  - @platformos/platformos-language-server-node@0.1.2
  - @platformos/platformos-language-server-browser@0.1.2

## 0.4.1

### Patch Changes

- Updated dependencies [7505f4a]
- Updated dependencies [cc01002]
- Updated dependencies [10a43c9]
- Updated dependencies [10a43c9]
- Updated dependencies [10a43c9]
- Updated dependencies [f3ccef1]
- Updated dependencies [2ca48d4]
- Updated dependencies [10a43c9]
- Updated dependencies [f3ccef1]
- Updated dependencies [10a43c9]
- Updated dependencies [6571780]
- Updated dependencies [10a43c9]
- Updated dependencies [2ca48d4]
- Updated dependencies [b70f159]
- Updated dependencies [10a43c9]
- Updated dependencies [10a43c9]
- Updated dependencies [c41ab09]
- Updated dependencies [2034fce]
  - @platformos/platformos-check-common@1.1.0
  - @platformos/platformos-common@0.2.0
  - @platformos/liquid-html-parser@0.2.0
  - @platformos/platformos-language-server-common@0.1.1
  - @platformos/platformos-language-server-node@0.1.1
  - @platformos/prettier-plugin-liquid@0.1.1
  - @platformos/platformos-language-server-browser@0.1.1

## 0.4.0

### Minor Changes

- 5e6180c: The extension forwards every platformOS source file to the language server, and highlights
  platformOS's own tags.

  **YAML got no language server at all.** `documentSelectors` had no `yaml` entry, so VS Code
  never forwarded a translation, table, user-profile-type or transactable-type buffer — no
  diagnostics, no completions, no go-to-definition on any of them, however much the lint had to
  say. The selectors are now derived from `SOURCE_FILE_EXTENSIONS` in
  `@platformos/platformos-common`, so WHICH extensions are platformOS sources stays one answer
  rather than two that must agree; only the extension-to-language-id mapping (both YAML
  spellings are the `yaml` language) is decided here.

  YAML selectors are anchored to the first segment of the app subtrees, because `.yml` is an
  extension VS Code also sees on masses of files that are not platformOS sources — opening
  `.github/workflows/ci.yml` or a `docker-compose.yml` no longer hands it to the language server
  to parse. Liquid and GraphQL need no such anchor: a `.liquid` file is a platformOS file
  wherever it sits, and narrowing it would take diagnostics away from anyone working outside a
  recognised subtree.

  The `json`/`jsonc` selectors are gone. platformOS serves JSON from `.json.liquid`, so a `.json`
  file is an asset rather than a source — and nothing could have been served through them anyway,
  since `JSONLanguageService` needs `jsonValidationSet.schemas()` and the platformOS docset
  returns `[]` for it. The `{config,locales,sections,templates}` paths they matched are Shopify's,
  not this platform's.

  **Syntax highlighting covers the platformOS tag inventory**, sourced from the parser's grammar
  so the two cannot drift: `graphql`, `parse_json`, `background`, `try`/`rc`, `function`, `export`,
  `cache`, `redirect_to`, `response_headers`, `response_status`, `spam_protection`, `yield` and
  the rest, plus the reserved literals (`empty`, `blank`, `nil`, `null`, `true`, `false`). Shopify's
  `sections` and `paginate` cases are removed. A tag the parser accepts but the inventory omits
  still highlights — just with the generic `entity.name.tag.liquid` scope rather than a
  `keyword.control` one.

### Patch Changes

- Updated dependencies [a8f4da9]
- Updated dependencies [a8f4da9]
- Updated dependencies [cf80cfa]
- Updated dependencies [8f1beea]
- Updated dependencies [cf80cfa]
- Updated dependencies [cf80cfa]
- Updated dependencies [7e7f1cd]
- Updated dependencies [a8f4da9]
- Updated dependencies [4567a07]
- Updated dependencies [f644a30]
- Updated dependencies [a8f4da9]
- Updated dependencies [cf80cfa]
- Updated dependencies [f15573d]
- Updated dependencies [cf80cfa]
- Updated dependencies [d7374a8]
- Updated dependencies [cf80cfa]
- Updated dependencies [cf80cfa]
- Updated dependencies [280a66f]
- Updated dependencies [e3a7fb0]
- Updated dependencies [cf80cfa]
- Updated dependencies [a8f4da9]
- Updated dependencies [5e6180c]
- Updated dependencies [280a66f]
- Updated dependencies [4b6e0aa]
- Updated dependencies [c0907ab]
- Updated dependencies [f15573d]
- Updated dependencies [cf80cfa]
- Updated dependencies [cf80cfa]
- Updated dependencies [cf80cfa]
  - @platformos/platformos-common@0.1.0
  - @platformos/platformos-check-common@1.0.0
  - @platformos/platformos-language-server-common@0.1.0
  - @platformos/prettier-plugin-liquid@0.1.0
  - @platformos/liquid-html-parser@0.1.0
  - @platformos/platformos-language-server-node@0.1.0
  - @platformos/platformos-language-server-browser@0.1.0

## 0.3.10

### Patch Changes

- Improved checks
- Updated dependencies
  - @platformos/platformos-language-server-browser@0.0.19
  - @platformos/platformos-language-server-common@0.0.19
  - @platformos/platformos-language-server-node@0.0.19
  - @platformos/platformos-check-common@0.0.19
  - @platformos/prettier-plugin-liquid@0.0.17
  - @platformos/liquid-html-parser@0.0.17

## 0.3.9

### Patch Changes

- Additional checks and improvements
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.16
  - @platformos/platformos-check-common@0.0.18
  - @platformos/platformos-language-server-browser@0.0.18
  - @platformos/platformos-language-server-common@0.0.18
  - @platformos/platformos-language-server-node@0.0.18
  - @platformos/prettier-plugin-liquid@0.0.16

## 0.3.8

### Patch Changes

- Updated dependencies
  - @platformos/platformos-check-common@0.0.17
  - @platformos/platformos-language-server-common@0.0.17
  - @platformos/platformos-language-server-node@0.0.17
  - @platformos/platformos-language-server-browser@0.0.17

## 0.3.7

### Patch Changes

- Improved Liquid Linting
  - Better metadata params validation — Reworked detection of undefined variables in page/partial metadata parameters, reducing false positives
  - Improved undefined object detection — More accurate identification of undefined objects in Liquid templates
  - Fixed invalid property detection — The unknown-property check now correctly catches more cases of invalid property access on objects

- Updated dependencies
  - @platformos/liquid-html-parser@0.0.15
  - @platformos/platformos-check-common@0.0.16
  - @platformos/platformos-language-server-browser@0.0.16
  - @platformos/platformos-language-server-common@0.0.16
  - @platformos/platformos-language-server-node@0.0.16
  - @platformos/prettier-plugin-liquid@0.0.15

## 0.3.6

### Patch Changes

- ctrl+click fix
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.14
  - @platformos/platformos-check-common@0.0.15
  - @platformos/platformos-language-server-browser@0.0.15
  - @platformos/platformos-language-server-common@0.0.15
  - @platformos/platformos-language-server-node@0.0.15
  - @platformos/prettier-plugin-liquid@0.0.14

## 0.3.5

### Patch Changes

- fix ctrl+click

## 0.3.4

### Patch Changes

- better ctrl click, more checks
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.13
  - @platformos/platformos-check-common@0.0.14
  - @platformos/platformos-language-server-browser@0.0.14
  - @platformos/platformos-language-server-common@0.0.14
  - @platformos/platformos-language-server-node@0.0.14
  - @platformos/prettier-plugin-liquid@0.0.13

## 0.3.3

### Patch Changes

- **MissingRenderPartialArguments**: Reports an error when required `@param` arguments declared in a partial's LiquidDoc are not provided at the `{% render %}` call site.
- **NestedGraphQLQuery**: Detects N+1 query patterns — `{% graphql %}` tags inside `{% for %}`/`{% tablerow %}` loops. Also follows `{% function %}` and `{% render %}` calls transitively to detect indirect GraphQL queries. Skips loops wrapped in `{% cache %}` or `{% background %}`.
- Added **GraphQLFieldCompletionProvider**: Provides completions for GraphQL field names.
- Added **GraphQLFieldHoverProvider**: Shows hover documentation for GraphQL fields.
- Added `theme_render_rc` as a new document type, enabling the `{% theme_render_rc %}` tag to resolve partials through configurable `theme_search_paths` defined in `app/config.yml`.
- **DocumentsLocator**: New `locateWithSearchPaths()` method resolves partials using prioritized search paths, including dynamic paths with `{{ }}` Liquid expressions that expand by enumerating subdirectories.
- **loadSearchPaths()**: New utility to read and parse `theme_search_paths` from `app/config.yml`.
- **TranslationKeyExists**: Refactored to load all defined keys (app-level and module-level) in a single pass. Now suggests nearest matching keys using Levenshtein distance when a translation key is not found.
- Extracted shared translation utilities into `translation-utils.ts` for module discovery and key loading.
- Added `levenshtein.ts` utility for fuzzy key matching.
- Added support for `{% try %}...{% catch error %}` — the error variable in catch branches is now correctly registered as defined, preventing false-positive "undefined object" warnings.
- `null`/`nil` literals are now treated as compatible with any `@param` type, preventing false type-mismatch errors when passing null values to partials.
- `recursiveReadDirectory` now gracefully handles `ENOENT` errors instead of crashing when a directory doesn't exist.
- **MissingPartial** check updated to support `theme_render_rc` tag resolution through search paths.
- Extracted `tryExtractAssignUrl()` helper to deduplicate assign-to-URL resolution logic shared between `MissingPage` check and `buildVariableMap`.
- Fixed `buildVariableMap` to correctly recurse into block tags (`{% if %}`, `{% for %}`) whose position spans beyond the cursor offset — previously assigns inside such blocks could be missed.
- **SearchPathsLoader**: Now caches `theme_search_paths` per root URI to avoid re-reading `app/config.yml` on every request. Invalidated when file watchers detect config changes.
- Immediate cache invalidation on `app/config.yml` save (via `onDidSaveTextDocument`) so go-to-definition doesn't see stale data.
- Bulk file-watcher threshold extracted to `BULK_PAGE_CHANGE_THRESHOLD` constant.
- **RouteTable**: Added `routeCount()` method returning total number of route entries.
- Route table build errors are now properly handled — a failed build resets the cached promise so subsequent attempts can retry.
- `MissingPartial` check simplified with a shared `reportIfMissing()` helper, reducing code duplication across `RenderMarkup`, `FunctionMarkup`, and `GraphQLMarkup` visitors.
- AST traversal helpers (`getTraversableChildren`, `getTraversableMarkup`) extracted in `url-helpers.ts`.
- `MissingPage` check front-loads route table building in `onCodePathStart` instead of lazy-loading per element visit.
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.12
  - @platformos/platformos-check-common@0.0.13
  - @platformos/platformos-language-server-browser@0.0.13
  - @platformos/platformos-language-server-common@0.0.13
  - @platformos/platformos-language-server-node@0.0.13
  - @platformos/prettier-plugin-liquid@0.0.12

## 0.0.12

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.11
  - @platformos/platformos-check-common@0.0.12
  - @platformos/platformos-language-server-browser@0.0.12
  - @platformos/platformos-language-server-common@0.0.12
  - @platformos/platformos-language-server-node@0.0.12
  - @platformos/prettier-plugin-liquid@0.0.11

## 0.0.11

### Patch Changes

- @platformos/platformos-language-server-node@0.0.11
- @platformos/platformos-language-server-browser@0.0.11
- @platformos/platformos-language-server-common@0.0.11
- @platformos/platformos-check-common@0.0.11

## 0.0.10

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.10
  - @platformos/platformos-check-common@0.0.10
  - @platformos/platformos-language-server-browser@0.0.10
  - @platformos/platformos-language-server-common@0.0.10
  - @platformos/platformos-language-server-node@0.0.10
  - @platformos/prettier-plugin-liquid@0.0.10

## 0.0.9

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.9
  - @platformos/platformos-check-common@0.0.9
  - @platformos/platformos-language-server-browser@0.0.9
  - @platformos/platformos-language-server-common@0.0.9
  - @platformos/platformos-language-server-node@0.0.9
  - @platformos/prettier-plugin-liquid@0.0.9

## 0.0.8

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.8
  - @platformos/platformos-check-common@0.0.8
  - @platformos/platformos-language-server-browser@0.0.8
  - @platformos/platformos-language-server-common@0.0.8
  - @platformos/platformos-language-server-node@0.0.8
  - @platformos/prettier-plugin-liquid@0.0.8

## 0.0.7

### Patch Changes

- Update dependencies
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.7
  - @platformos/platformos-check-common@0.0.7
  - @platformos/platformos-language-server-browser@0.0.7
  - @platformos/platformos-language-server-common@0.0.7
  - @platformos/platformos-language-server-node@0.0.7
  - @platformos/prettier-plugin-liquid@0.0.7

## 0.0.6

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.6
  - @platformos/platformos-check-common@0.0.6
  - @platformos/platformos-language-server-browser@0.0.6
  - @platformos/platformos-language-server-common@0.0.6
  - @platformos/platformos-language-server-node@0.0.6
  - @platformos/prettier-plugin-liquid@0.0.6

## 0.0.5

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.5
  - @platformos/platformos-check-common@0.0.5
  - @platformos/platformos-language-server-browser@0.0.5
  - @platformos/platformos-language-server-common@0.0.5
  - @platformos/platformos-language-server-node@0.0.5
  - @platformos/prettier-plugin-liquid@0.0.5

## 0.0.4

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.4
  - @platformos/platformos-check-common@0.0.4
  - @platformos/platformos-language-server-browser@0.0.4
  - @platformos/platformos-language-server-common@0.0.4
  - @platformos/platformos-language-server-node@0.0.4
  - @platformos/prettier-plugin-liquid@0.0.4

## 0.0.3

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.3
  - @platformos/platformos-check-common@0.0.3
  - @platformos/platformos-language-server-browser@0.0.3
  - @platformos/platformos-language-server-common@0.0.3
  - @platformos/platformos-language-server-node@0.0.3
  - @platformos/prettier-plugin-liquid@0.0.3

## 0.0.2

### Patch Changes

- Beta release
- Updated dependencies
  - @platformos/liquid-html-parser@0.0.2
  - @platformos/platformos-check-common@0.0.2
  - @platformos/platformos-language-server-browser@0.0.2
  - @platformos/platformos-language-server-common@0.0.2
  - @platformos/platformos-language-server-node@0.0.2
  - @platformos/prettier-plugin-liquid@0.0.2
