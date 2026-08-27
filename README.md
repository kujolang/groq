# Kujo Groq Provider

Native Groq OpenAI-compatible chat client with Groq reasoning, tools, vision, and an AI SDK adapter.

```bash
kujo package-add github:kujolang/groq@v0.1.0
export GROQ_API_KEY=your-key
```

```kujo
from groq import create_client, client_chat
c := create_client({})
r := client_chat(c, {"model":"llama-3.3-70b-versatile","messages":[{"role":"user","content":"Hello"}],"reasoning_effort":"high"})
```

Native use preserves Groq response fields, reasoning controls, tools, and usage metadata. `groq_provider()` supplies normalized AI SDK chat and streaming semantics. Tests are offline and credential-free.
