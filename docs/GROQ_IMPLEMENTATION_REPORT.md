# Groq Implementation Report

## Executive Summary

Initial Kujo Groq package for the documented Groq OpenAI-compatible HTTP API, with a provider-qualified native client and pure AI SDK driver.

## Official API Evidence / Evidence Date

Groq's official SDK documents `GROQ_API_KEY`, clients, chat, function calling, structured outputs, and model-specific reasoning. Groq documentation documents bearer authentication, `api.groq.com/openai/v1`, OpenAI compatibility, streaming, citations, and Compound systems. Evidence date: 2026-08-27.

## Protocol Classification

OPENAI-COMPATIBLE WITH PROVIDER EXTENSIONS. Groq documents compatibility with OpenAI clients while adding citations, Compound systems, and Groq-specific metadata.

## Architecture / Native API Coverage

Native client: `src/groq.kujo`; AI SDK adapter: `src/provider.kujo`; root exports: `groq.kujo`. Chat, model listing, SSE parsing, tools, reasoning options, and usage are covered.

## Public Exports

`create_client`, `chat`, `client_chat`, `client_models`, `parse_stream`, `groq_provider`, `groq_driver`.

## Kujo Requirement / AI SDK Dependency

Current main requires Kujo 1.6.0 and pins `github:kujolang/ai-sdk@f3126dded28102f40d0ddecd50a559105c66f905`.

## Authentication / Native Semantics / Streaming

Bearer `GROQ_API_KEY`, HTTPS enforcement, URL credential rejection, redaction, protected headers, and OpenAI-compatible SSE parsing. Native response fields remain in raw provider data.

## Tools / Structured Output / Reasoning / Multimodal / Embeddings

Tools, response format, reasoning, and multimodal request fields remain provider-owned. Vision is declared where model-supported. Embeddings are not claimed.

## Usage / Finish Reasons / Errors

Prompt/completion/total usage maps where supplied. Native error payloads and provider codes are retained subject to redaction.

## AI SDK Driver / Security / Tests

Pure descriptor/decoder hooks with no network I/O or policy bypass. Two deterministic offline files plus installed consumer smoke are included.

## Clean-Room Install / Installed Consumer Smoke

Passed with Kujo v1.0.2, including immutable Kennel add/install/reinstall/validate and installed consumer smoke with `KUJO_MODULE_PATH` unset.

## Live Validation

SKIPPED — credentials/environment unavailable.

## AI SDK Changes / Kujo Changes / Kennel Changes

None.

## Contract Conformance / Limitations

See `GROQ_PROVIDER_PACKAGE_CONFORMANCE.md`. Native gRPC SDK semantics, image/video generation endpoints, files, batch jobs, and realtime features are outside this initial HTTP package.
