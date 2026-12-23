# Changelog

## 0.2.0 - 2026-12-22

- Use the documented inference router and preserve chat stream metadata.
- Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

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
