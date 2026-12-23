# Hugging Face Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/huggingface/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Hugging Face Inference Providers for Kujo. Use one Hugging Face token to route
chat and native inference tasks through the selected model and provider policy.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

The current package requires Kujo 1.6.0 or newer.

```bash
kujo run /path/to/kennel/kennel.kujo -- add github:kujolang/huggingface@v0.2.0 --alias huggingface
kujo run /path/to/kennel/kennel.kujo -- install
export HF_TOKEN=your-token
```

## 30-second quick start

```kujo
from huggingface import create_client, chat

client := create_client({
    "model": "openai/gpt-oss-120b:fastest",
    "provider": "auto",
})

request := {
    "messages": [
        {
            "role": "user",
            "content": "Explain Kujo in one sentence.",
        },
    ],
}

result := chat(client, request)
if result["ok"] {
    print(result["output_text"])
} else {
    print(result["message"])
    exit(1)
}
```

## Native Provider API

For chat, `provider` defaults to `auto`. A named provider becomes a
suffix on the model ID. An explicit suffix on the model takes precedence,
including routing policies such as `:fastest`, `:cheapest`, and
`:preferred`. Pass `"stream": true` for buffered SSE events and joined
`output_text`.

```kujo
from huggingface import create_client, chat, feature_extraction, list_models

client := create_client({
    "token": env("HF_TOKEN"),
    "model": "openai/gpt-oss-120b:fastest",
    "provider": "auto",
})

chat_result := chat(client, {
    "messages": [
        {
            "role": "user",
            "content": "Give me a concise deployment checklist.",
        },
    ],
})

embedding_result := feature_extraction(client, {
    "model": "sentence-transformers/all-MiniLM-L6-v2",
    "inputs": ["Kujo is AI-native.", "Kujo packages are deterministic."],
})

models_result := list_models(client)
```

Native feature extraction uses the HF Inference provider and returns the vector
data in `result["data"]`. Native model listing uses the chat router's model
catalog and accepts an optional token. The AI SDK adapter covers chat.

## AI SDK integration

Chat uses the public AI SDK OpenAI-compatible driver because Hugging Face
documents `https://router.huggingface.co/v1` as its compatible chat endpoint.

```kujo
from huggingface import huggingface_provider
from ai_sdk import generate_text

provider := huggingface_provider({
    "model": "openai/gpt-oss-120b:fastest",
})

result := generate_text(provider, {
    "messages": [
        {
            "role": "user",
            "content": "Name one benefit of provider routing.",
        },
    ],
})

print(result["text"])
```

## Authentication and security

Set `HF_TOKEN` with a Hugging Face token that has Inference Providers access.
The client sends it to the official HTTPS router at
`router.huggingface.co` and disables redirects. Native results and errors
are scrubbed for the configured token. The package accepts the router origin
or its `/v1` base as configuration.

## Testing and docs

From the source checkout, install the pinned SDK dependency and run the gate.

```bash
kujo run /path/to/kennel/kennel.kujo -- install
bash scripts/release_quality_gate.sh
```

The tests use deterministic, credential-free fixtures. See the implementation
and conformance reports in [`docs/`](docs/).
