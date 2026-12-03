# Changelog

All notable changes to this module are documented in this file.

## [v0.1.0] - 2026-12-03

First tagged release.

### Changed

- **Import the module as `unger.software/go-astvisit`.** The import path moved from `github.com/ungerik/go-astvisit`; the code stays in the same GitHub repository. Replace the old path in your imports and `go.mod`. If `go get` or `go mod tidy` reports `module declares its path as: unger.software/go-astvisit but was required as: github.com/ungerik/go-astvisit`, your code still uses the old path.
- Updated dependencies: `golang.org/x/tools` v0.53.0, `golang.org/x/mod` v0.43.0, `golang.org/x/sync` v0.25.0 and `go.yaml.in/yaml/v3` v3.0.6. The minimum Go version stays 1.26.0.
