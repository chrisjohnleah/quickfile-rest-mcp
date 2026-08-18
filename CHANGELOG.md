# Changelog

All notable changes follow [Keep a Changelog](https://keepachangelog.com/) and
this project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Plain-English jobs resource (`quickfile://help/jobs`).
- Prompts for who has not paid, untagged bank lines, and logging a receipt.

### Fixed

- Treat a blank or example-file `QUICKFILE_API_TOKEN` as unset so the server
  still starts in catalogue-only mode.
- Point `npm start` at `dist/index.js`, the file the build actually emits.

## [0.1.0] - 2026-07-25

### Added

- MCP tools for every operation in QuickFile's REST API v2 Swagger document.
- Personal bearer-token authentication.
- Typed path, query, body, and multipart parameters generated from Swagger.
- Read-only, idempotent, and destructive MCP annotations.
- Mutation confirmation gates, rate-limit metadata, response-size limits, and
  secret-safe errors.
- Mock contract tests and live unauthenticated endpoint checks.

[Unreleased]: https://github.com/chrisjohnleah/quickfile-rest-mcp/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/chrisjohnleah/quickfile-rest-mcp/releases/tag/v0.1.0
