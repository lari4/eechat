# Agent Pipelines Documentation

## Overview

This document describes all possible agent workflows and pipelines in the eechat application. Each pipeline represents a different execution path through the system, showing how prompts, data, and AI responses flow from user input to final output.

## Table of Contents

1. [Standard Chat Pipeline](#1-standard-chat-pipeline)
2. [RAG (Knowledge Base) Pipeline](#2-rag-knowledge-base-pipeline)
3. [MCP Tool Integration Pipeline](#3-mcp-tool-integration-pipeline)
4. [Session Summary Generation Pipeline](#4-session-summary-generation-pipeline)
5. [Multi-Provider Pipeline](#5-multi-provider-pipeline)
6. [Streaming Response Pipeline](#6-streaming-response-pipeline)

---

## 1. Standard Chat Pipeline

This is the most basic pipeline for simple conversational interactions without RAG or tools.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER INPUT                               │
│                    (Chat message sent)                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                  FRONTEND (React/Electron)                       │
│  • src/api/request.ts                                            │
│  • Formats message with role: 'user'                             │
│  • Retrieves session settings                                    │
│  • Sends to backend API                                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              CHAT CONTROLLER                                     │
│  • /electron/server/app/controller/chat.js                       │
│  • Method: sendMessageLocal()                                    │
│  • Receives: { model, messages, sessionId }                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                   CHAT SERVICE                                   │
│  • /electron/server/app/service/chat.js                          │
│  • Method: sendMessageLocal()                                    │
│  • Saves user message to database                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              SESSION SETTINGS RETRIEVAL                          │
│  • Fetch session configuration:                                  │
│    - systemPrompt (default: "You are a helpful assistant")       │
│    - temperature (default: 0.6)                                  │
│    - top_p (default: 1)                                          │
│    - presence_penalty (default: 0)                               │
│    - frequency_penalty (default: 0)                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              PROMPT BUILDING - NO ENHANCEMENTS                   │
│  • /electron/server/app/service/prompt.js                        │
│  • Method: buildSystemPrompt()                                   │
│  • Input: (systemPrompt, null, null, null)                       │
│  • Output: systemPrompt only                                     │
│                                                                   │
│  Result: "You are a helpful assistant"                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              MESSAGE FORMATTING                                  │
│  • Create OpenAI-compatible message array:                       │
│    [                                                              │
│      { role: 'system', content: <systemPrompt> },                │
│      { role: 'user', content: <message1> },                      │
│      { role: 'assistant', content: <response1> },                │
│      { role: 'user', content: <currentMessage> }                 │
│    ]                                                              │
│                                                                   │
│  • Merge consecutive messages with same role (DeepSeek req.)     │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM SERVICE SELECTION                               │
│  • /electron/server/app/service/llm/common.js                    │
│  • Method: chat()                                                │
│  • Creates OpenAI client with provider config                    │
│  • Prepares request parameters:                                  │
│    {                                                              │
│      model: model_id,                                            │
│      messages: messagesWithSystemPrompt,                         │
│      stream: true,                                               │
│      temperature: sessionSettings.temperature,                   │
│      top_p: sessionSettings.top_p,                               │
│      presence_penalty: sessionSettings.presence_penalty,         │
│      frequency_penalty: sessionSettings.frequency_penalty        │
│    }                                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              API CALL TO LLM PROVIDER                            │
│  • Providers: OpenAI, DeepSeek, Anthropic, Ollama, Gemini       │
│  • Uses streaming: true for real-time responses                  │
│  • Returns: ReadableStream                                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              STREAM HANDLING                                     │
│  • Method: handleStream()                                        │
│  • Sets headers:                                                 │
│    - Content-Type: text/event-stream;charset=utf-8              │
│    - Cache-Control: no-cache                                     │
│    - Connection: keep-alive                                      │
│                                                                   │
│  • For each chunk:                                               │
│    1. Parse chunk.choices[0].delta.content                       │
│    2. Accumulate in assistantMessage variable                    │
│    3. Write JSON chunk to response stream                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              RESPONSE STREAMING TO FRONTEND                      │
│  • ctx.res.write(JSON.stringify(chunk) + '\n')                   │
│  • Frontend receives token-by-token                              │
│  • Displays real-time response                                   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              SAVE ASSISTANT RESPONSE                             │
│  • Method: saveMsg()                                             │
│  • Saves complete assistant message to database                  │
│  • Links to session_id                                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              END RESPONSE STREAM                                 │
│  • ctx.res.end()                                                 │
│  • Pipeline complete                                             │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow Example

**Input:**
```javascript
{
  model: { id: "deepseek-chat", provider_id: "deepseek" },
  messages: [
    { role: "user", content: "What is the capital of France?" }
  ],
  sessionId: "abc123"
}
```

**System Prompt Built:**
```
You are a helpful assistant
```

**Messages Sent to LLM:**
```javascript
[
  { role: "system", content: "You are a helpful assistant" },
  { role: "user", content: "What is the capital of France?" }
]
```

**Response Streaming:**
```javascript
// Chunk 1
{ choices: [{ delta: { content: "The" } }] }

// Chunk 2
{ choices: [{ delta: { content: " capital" } }] }

// Chunk 3
{ choices: [{ delta: { content: " of" } }] }

// ... continues until complete
```

**Final Response Saved:**
```
"The capital of France is Paris."
```

---

