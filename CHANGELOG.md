# Changelog

## Unreleased

- Use the documented router routes and methods for native feature extraction
  and model listing, and encode named chat providers as model suffixes.
- Validate the official HTTPS origin, block redirects, and scrub credentials
  from native responses.
- Parse buffered SSE, preserve compatible chat tools and usage, and use the
  common pinned AI SDK dependency. The current package requires Kujo 1.6.0.

## 0.1.2 - 2026-08-27

- Added the installed consumer smoke and final conformance evidence.

## 0.1.1 - 2026-08-27

- Fixed explicit package-root exports for installed consumer imports.

## 0.1.0 - 2026-08-27

- Initial Hugging Face Inference Providers client and AI SDK chat provider.
