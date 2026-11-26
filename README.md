# Kujo Groq Provider

[![Version](https://img.shields.io/badge/version-0.1.1-black)](https://github.com/kujolang/groq/tree/v0.1.1)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

Fast Groq inference for Kujo through Groq's OpenAI-compatible API.

## Install

The current package requires Kujo 1.6.0 or newer.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/groq@40d4e593e0d8ee597f2c245d7df4681fac216390 \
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
