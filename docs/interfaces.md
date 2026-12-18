# URL Codex Interfaces

This document defines the architectural boundaries for `@dashkite/url-codex`.
For complete signatures and usage details, read [Reference](reference.md) and [README](../README.md).

## Public Interface

The public interface contains the entry points exported to external consumers via `@dashkite/url-codex`, `@dashkite/url-codex/parsers`, and the `@dashkite/url-codex/*` module subpaths.
Callers at this boundary are untrusted.
Public entry points MUST validate preconditions, verify template syntax and variable binding types, and fail fast by throwing an `Error` on contract violations.

- **Root Codec Entry Points (`@dashkite/url-codex`)**:
  - [`encode`](reference.md#encode): Curried template interpolator that parses a URL template and injects validated `bindings` (enforcing required variables alongside scalar string, array, and object value constraints per modifier) to produce an encoded URL string.
  - [`decode`](reference.md#decode): Curried URL destructurer that compiles a URL template into a parser pipeline and extracts structured variable bindings from a target URL string, failing fast on malformed templates or literal mismatches.
  - `match`: Curried companion to `decode` that returns the extracted bindings object when a target URL satisfies the template, returns `undefined` on URL parse failures, and rethrows template or contract errors.
- **Parser Subpath Exports (`@dashkite/url-codex/parsers`)**:
  - `template`: Parses a URL template string containing `{variable}` expressions and `?`, `~`, `*`, or `+` modifiers into a structured syntax tree (`{ origin, path, query }`), requiring at least an origin or a path component.
  - `url`: Parses a literal URL string into a structured syntax tree (`{ origin, path, query }`), requiring at least an origin or a path component.
- **Module Subpath Wildcard (`@dashkite/url-codex/*`)**:
  - Exposes compiled modules under `src/` (such as `@dashkite/url-codex/encode` and `@dashkite/url-codex/decode`) for direct subpath imports in browser and Node.js runtimes.

## Internal Interfaces

Internal interfaces represent boundaries between internal subsystems within `src/`.
Callers at these boundaries are trusted.
These functions and combinators assume upstream contracts are satisfied and MUST NOT duplicate defensive runtime guards.

- **Lexical Parser Combinators (`src/parsers/common.coffee`)**:
  - `protocol`, `scheme`, `name`, `component`, `symbol`, `value`, `assignment`: Shared `@dashkite/parse` combinators defining lexical productions for URL schemes, lowercased domain labels, percent-decoded path segments, variable identifiers, and query key-value pairs.
- **Syntax Tree Traversal and Shared Helpers (`src/traverse.coffee`, `src/helpers.coffee`)**:
  - `traverse` (`src/traverse.coffee`): Clones a parsed URL or template syntax tree, evaluates embedded expression nodes through an optional `expression` callback, and dispatches `protocol`, `domain`, `path`, `query`, and `missing` handlers.
  - `failure`, `flatten` (`src/helpers.coffee`): Constructs interpolated `Error` instances from `src/failures.yaml` message templates and flattens one level of nested arrays across iterable pipelines.
- **Component Decoding Visitors (`src/decode/*`)**:
  - `Protocol` (`src/decode/protocol.coffee`): Provides `Protocol.visitor` to generate scheme-matching combinators during `decode` traversal.
  - `visitor` (`src/decode/domain.coffee`), `visitor` (`src/decode/path.coffee`), `visitor` (`src/decode/query.coffee`): Component visitor builders that populate default bindings and assemble `@dashkite/parse` combinators for domain labels, absolute or relative path segments, and required or wildcard query parameters.
  - `evaluate` (`src/decode/helpers.coffee`): Dispatches syntax tree literals, key-value assignments, and modified variable expressions (`default`, `?`, `*`, `+`) to component visitor handler maps.

## Boundary Evolution

Boundaries are fluid during active development.
Authors MAY adjust boundaries between internal and public categories provided they update the Contract Triad in lockstep:
1. Update Code: Add boundary precondition validation when promoting an internal symbol to public, or remove redundant defensive guards when demoting a public symbol to internal.
2. Update Tests: Add or update boundary rejection tests and postcondition assertions in the corresponding test module.
3. Update Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
