# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- glimmer-datastar is pinned to v0.1.16 and glimmer-tui to v0.3.3.

## [0.1.0] - 2026-12-06

### Added

- A native thin client for Datastar-style apps, on glimmer. A page streams
  as data over SSE, is drawn through any glimmer backend, and is patched by
  `datastar-patch-elements` and `datastar-patch-signals`. User actions send
  signals back.
- Signals as per-leaf ratoms, with RFC 7386 merge-patch and Datastar's
  `_`-local filter.
- Datastar's expressions as EDN, or as strings of it, with no host access.
- The `data-*` attributes, with Datastar's attribute-name syntax read by
  syntax.
- A store with per-id cells and keyed glimmer components. glimmer's
  reconciler does the morph, and all eight patch modes are supported.
- Requests with Datastar's retry and backoff, and per-element cancellation.
- An EDN codec by default, and a JSON codec for Datastar servers.
- A `json_counter` example: a JSON server on glimmer-datastar's middleware,
  with its client on GTK or the terminal.
- The MIT license.

### Changed

- ring-chez-adapter is at 0.13.1. It brings jolt-crypto 0.6.0, which fixes
  deflate and uncompress throwing `EOFException` on about one zlib input in
  65536.
- glimmer-datastar is pinned to v0.1.14.
