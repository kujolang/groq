# Kujo Groq Provider

[![Version](https://img.shields.io/badge/version-0.1.1-black)](https://github.com/kujolang/groq/releases/tag/v0.1.1)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

Fast Groq inference for Kujo through Groq's OpenAI-compatible API.

## Install

```bash
kujo run /path/to/kennel/kennel.kujo \
  --interpreter \
  -- add github:kujolang/groq@v0.1.1 \
  --alias groq
kujo run /path/to/kennel/kennel.kujo --interpreter -- install
export GROQ_API_KEY=your-key
```

## 30-second quick start

```kujo
from groq import create_client, client_chat

client := create_client({})
request := {
    "model": "llama-3.3-70b-versatile",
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

The native layer preserves Groq response fields, reasoning controls, tools, Compound behavior, supported vision, citations, and usage metadata.

## AI SDK integration

`groq_provider({"model": "llama-3.3-70b-versatile"})` supplies normalized chat and streaming semantics through the compatible driver.

## Authentication and security

Set `GROQ_API_KEY`. Remote endpoints require HTTPS; credentials are redacted and protected headers cannot be overridden.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default gate is deterministic and offline. See [docs/](docs/) for implementation and Contract v1 evidence.
