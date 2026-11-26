# Groq repository hardening

Baseline `b2fa992`. Verification used offline fixtures on macOS x86_64. No provider account or inference calls were used.

- Native requests canonicalize HTTPS endpoints, route models and completions through the same authentication policy, block redirect replay, and scrub configured credentials from structured responses and wire output. Buffered SSE handles fragmented frames and CRLF and requires the protocol terminal marker.
- The compatible driver preserves prepared messages, tools, reasoning, and Compound options. Requests use `max_completion_tokens`. Streamed and single-response envelopes retain finish reasons, usage, and Groq's `x_groq` receipts.
- The current default example uses `openai/gpt-oss-120b`. Kennel pins AI SDK `f3126dded28102f40d0ddecd50a559105c66f905` and the provider requires Kujo 1.6.0 or newer.
- Six regression checks failed against the baseline. All ten passed against the hardened source on released Kujo 1.6.0 and the 1.10.0 development runtime. A clean archive passed the quick-start check and yielded identical consumer results in both 1.10.0 execution engines.
- A 3,000-frame fixture on Kujo 1.6.0 produced the same event hash across five runs per revision. Median parser time fell from 1,607 ms to 86 ms.

Groq sources include the [API reference](https://console.groq.com/docs/api-reference), [reasoning controls](https://console.groq.com/docs/reasoning), [model catalog](https://console.groq.com/docs/models), and [deprecation history](https://console.groq.com/docs/deprecations).
