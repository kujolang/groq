# Kujo Groq Provider

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/groq/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

Fast Groq inference for Kujo through Groq's OpenAI-compatible API.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The driver tests require the pinned SDK and fail with v1.2.0.

The current package requires Kujo 1.6.0 or newer.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/groq@v0.2.0 \
  --alias groq
kujo run /path/to/kennel/kennel.kujo -- install
export GROQ_API_KEY=your-key
```

## 30-second quick start

```kujo
from groq import create_client, client_chat

client := create_client({})
request := {
    "model": "openai/gpt-oss-120b",
    "messages": [
        {
            "role": "user",
            "content": "Hello from Kujo!"
        }
    ]
}

result := client_chat(client, request)

print(result["data"]["choices"][0]["message"]["content"])
```

## Native API

The native layer preserves Groq response fields, reasoning, tools, Compound
options, supported media, and citations. Pass `"stream": true` to read buffered
SSE frames in `result["events"]`. `client_models` returns the transport Result.

## AI SDK integration

`groq_provider({"model": "openai/gpt-oss-120b"})` supplies normalized chat and streaming semantics through the compatible driver.

## Authentication and security

Set `GROQ_API_KEY`. Requests validate HTTPS endpoints and disable redirects.
The SDK protects bearer and content headers and keeps Groq terminal
accounting and metadata in the response.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default gate is deterministic and offline. See [docs/](docs/) for implementation and Contract v1 evidence.
