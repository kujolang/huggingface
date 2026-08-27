# Hugging Face Implementation Report

## Executive Summary

Native Hugging Face Inference Providers client for routed chat, feature
extraction, and model listing, with a chat-only AI SDK provider factory.

## Official API Evidence

- Inference Providers: https://huggingface.co/docs/inference-providers
- Chat completion: https://huggingface.co/docs/inference-providers/tasks/chat-completion
- Provider selection: https://huggingface.co/docs/inference-providers/en/guides/inference-providers
- Hub model API: https://huggingface.co/docs/inference-providers/hub-api

## Evidence Date

2026-08-27.

## Protocol Classification

OPENAI-COMPATIBLE PRIMARY for chat, MODEL ROUTER for provider selection, and
MULTI-TASK ML PLATFORM for native task operations.

## Native Center of Gravity

Model/task inference through Hugging Face Inference Providers, with routing and
provider selection preserved as first-class request fields.

## Architecture

`src/huggingface.kujo` owns native REST requests, routing, endpoint policy,
authentication, errors, and task results. `src/provider.kujo` owns pure AI SDK
chat driver hooks over the documented OpenAI-compatible router.

## Native API Coverage

Chat completion, feature extraction, and `/v1/models` listing. Image, speech,
video, and dedicated Inference Endpoints are not claimed in this release.

## AI SDK Applicability Matrix

| Operation | Classification |
|---|---|
| Chat completion | AI SDK CHAT MAPPABLE |
| Feature extraction | NATIVE ONLY in this release |
| Model listing | NATIVE ONLY |
| Other task families | NATIVE ONLY / not in scope |

## Public Exports

`create_client`, `chat`, `feature_extraction`, `list_models`,
`huggingface_provider`, and `huggingface_driver`.

## Kujo Requirement

Kujo `>= 1.0.2`.

## Dependencies

AI SDK `github:kujolang/ai-sdk@v1.1.0` (immutable tag).

## Authentication

`HF_TOKEN` is sent as Bearer authentication to approved HTTPS Hugging Face
hosts. Embedded credentials, unsafe remote HTTP, unexpected hosts, control
characters, and secret leakage are rejected or redacted.

## Native Operations / Errors

The client preserves model, provider, task payloads, status codes, parsed raw
data, and a safe error body. Provider routing policies such as `:fastest` remain
part of the model string rather than being hidden in a generic abstraction.

## Streaming / Tools / Structured Output / Embeddings / Media

These capabilities are not advertised by this first release. Chat streaming
uses the compatible AI SDK transport path when requested by AI SDK core; native
task families remain native and are not falsely normalized as chat.

## AI SDK Driver

The driver implements the public descriptor, validation, chat encoding, response
decoding, and error decoding hooks. It performs no network I/O and does not
control transport, retries, budgets, or final normalized envelopes.

## Security

Credential-free fixture tests cover approved HTTPS hosts, embedded credentials,
redaction, malformed response handling, and native transport injection.

## Tests

`tests/native_tests.kujo` contains 4 tests and `tests/driver_tests.kujo` contains
2 tests. `scripts/release_quality_gate.sh` is the aggregate offline gate.

## Clean-Room Install

PASS — fresh Kennel project installed the immutable `v0.1.1` tag, resolved the immutable
AI SDK dependency, generated and reinstalled the lockfile, and ran the installed
consumer smoke with `KUJO_MODULE_PATH` unset.

## Installed Consumer Smoke

PASS — package-root native client, provider factory, and transitive AI SDK
driver resolution were verified; native fixture operations are covered by the
source release gate.

## Live Validation

SKIPPED — credentials/environment unavailable.

## AI SDK Changes

None.

## Kujo Changes

None.

## Kennel Changes

None.

## Contract Conformance

PASS — see `HUGGINGFACE_PROVIDER_PACKAGE_CONFORMANCE.md`.

## Limitations

This early package bounds native task coverage to routed chat, feature
extraction, and model listing. It does not fetch arbitrary provider-returned
media URLs or implement every Hugging Face task schema.
