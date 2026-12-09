# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.1] - 2020-12-9
### Added
 - Initial release.
 - Add basic Python wrapper for HTTP clients.

## [0.0.2] - 2020-12-24
### Changed
 - Improve overall project documentation.

## [0.0.3] - 2020-12-31
### Changed
 - Align project boilerplate with Noos conventions.

## [0.0.4] - 2021-01-04
### Changed
 - Add `typing-extensions` Python dependency.

## [0.0.5] - 2021-01-05
### Changed
 - Bump Python version to v3.8.6.

## [0.0.6] - 2021-01-25
### Added
 - Add basic Python wrapper for TCP clients.

## [0.0.7] - 2021-01-29
### Changed
 - Align HTTP and WebSocket base clients.

## [0.0.8] - 2023-03-24
### Changed
 - Allow non-Json body in POST/PUT/PATCH HTTP requests.

## [0.0.9] - 2023-08-04
### Changed
 - Upgrade python version to 3.11.4.
 - Remove deprecated library: cgi.

## [0.0.10] - 2023-09-18
### Changed
 - Bump poetry to v1.5.1.

## [0.0.11] - 2024-11-14
### Changed
 - Update Websocket send method signature.

## [0.0.12] - 2025-01-13
### Changed
 - Upgrade python version to 3.12.8.

## [0.0.13] - 2025-01-31
### Changed
 - Expose type hinting to `mypy` via `py.typed`.

## [0.0.14] - 2025-03-26
### Added
 - Define a recursive type describing a deserialized JSON Python object.

## [0.1.0] - 2025-10-29
### Changed
 - Change CircleCI image to v3.12 instead of v3.12.8, droopping the patch version.
 - Migrate from Poetry to uv for project management.

## [0.2.0] - 2026-10-14
### Changed
 - Replace the `requests` dependency with `niquests`.

## [0.2.1] - 2026-11-11
### Added
 - Add a `JsonObject` alias for object-shaped JSON values.
### Changed
 - Drop the duplicate `bool` from the `Json` union.

## [0.3.0] - 2026-11-18
### Added
 - Add `noos_pyk.clients.tls.load_pkcs12_cert`, returning a `ClientCertificate` named tuple that `niquests.Session.cert` accepts.
 - Add the `pkcs12` extra, bringing in `cryptography`.
