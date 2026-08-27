# Hugging Face Provider Package Contract v1 Conformance

Contract: `KUJO_PROVIDER_PACKAGE_CONTRACT_V1.md`, version `1.0.1`.

| Requirement | Result | Evidence |
|---|---|---|
| README, license, source, tests | PASS | Required repository artifacts and onboarding README. |
| Native client and provider fidelity | PASS | Native client preserves task/routing payloads and raw data. |
| AI SDK public driver boundary | PASS | Pure driver hooks in `src/provider.kujo`. |
| Honest capabilities | PASS | Only chat is advertised to AI SDK; other tasks stay native. |
| Authentication/security | PASS | Host policy, HTTPS, embedded-credential rejection, redaction tests. |
| Errors and malformed responses | PASS | Fixture-backed status, redaction, and JSON containment tests. |
| Deterministic tests | PASS | 6 total tests, credential-free release gate. |
| Kennel manifest/dependencies/exports | PASS | Immutable AI SDK tag, Kujo minimum, explicit exports. |
| Clean-room distribution/reinstall | PASS | Fresh project and lockfile reinstall evidence in report. |
| Installed consumer | PASS | Root import, native operation, provider, and transitive AI SDK smoke. |
| Release metadata | PENDING | Re-run after the package-root export fix is tagged. |
| Documentation/agent guidance | PASS | README, examples, reports, and AGENTS.md. |

All applicable source Contract v1 MUST requirements pass. Distribution and
release evidence is refreshed after the corrected immutable tag is validated.
