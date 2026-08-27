# Agent Guidance

- Public native entrypoint: `src/huggingface.kujo`; provider factory: `src/provider.kujo`.
- Preserve Hugging Face model/task/provider routing and native response data.
- The AI SDK adapter is chat-only and uses the public compatible-driver boundary.
- Keep fixtures deterministic and credential-free; run the release gate before release.
- Keep host validation, protected headers, redaction, and malformed-response containment intact.
- Do not add Hugging Face-specific branches to AI SDK core or claim unsupported tasks.
