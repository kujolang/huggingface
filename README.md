# Hugging Face Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.1.0-black)](https://github.com/kujolang/huggingface/releases/tag/v0.1.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Hugging Face Inference Providers for Kujo. Use one Hugging Face token to route
chat and native inference tasks through the selected model and provider policy.

## Install

```bash
kujo kennel add github:kujolang/huggingface@v0.1.0
kujo kennel install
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
print(result["output_text"])
```

## Native Provider API

The native client follows the Hugging Face Inference Providers mental model:
the model selects the routed task, while `provider` can be `auto` or a named
Inference Provider. Models can also use `:fastest`, `:cheapest`, and
`:preferred` policies.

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

Use native task operations for feature extraction, text-to-image, speech, and
other Inference Provider tasks. The OpenAI-compatible endpoint is chat-only.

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
The client sends it only to approved Hugging Face HTTPS hosts, rejects embedded
URL credentials and unsafe remote HTTP, and redacts it from native errors.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

Default tests are deterministic and credential-free. See the implementation
and conformance reports in [`docs/`](docs/).
