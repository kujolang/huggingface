# Hugging Face repository hardening

Baseline `cf6f72f`. The native client, compatible driver, release gate and installed package were reviewed using credential-free fixtures.

- Native chat uses model suffixes for named providers or routing policies. Model discovery sends a bodyless GET to `/v1/models`. Feature extraction sends the task payload to `/hf-inference/models/{model}/pipeline/feature-extraction`.
- Requests confine the bearer token to the official HTTPS router and disable redirects. Native results retain request IDs and typed provider data with configured-token redaction. Chat rejects malformed bodies and interrupted streams.
- Native SSE reassembles fragments and returns vendor events alongside joined text. The compatible driver preserves prepared tool and image turns, streamed tool deltas, terminal usage and cache counts.
- The manifest requires Kujo 1.6.0 and pins AI SDK `f3126dded28102f40d0ddecd50a559105c66f905`. Nine regression checks failed against the baseline. All 14 tests and the quick-start check passed with released Kujo 1.6.0 and the 1.10.0 development runtime. A clean archive produced matching VM and interpreter output.
- Median buffered parser times for 1,001, 3,001 and 6,001 events were 62 ms, 176 ms and 335 ms on released Kujo 1.6.0 and macOS x86_64. Each size had three measured runs after warm-up with a consistent event count and digest.

Primary sources include the [router API](https://huggingface.co/docs/inference-providers/hub-api), [chat API](https://huggingface.co/docs/inference-providers/tasks/chat-completion), [feature extraction](https://huggingface.co/docs/inference-providers/tasks/feature-extraction), and [provider client source](https://github.com/huggingface/huggingface_hub/blob/main/src/huggingface_hub/inference/_providers/hf_inference.py).
