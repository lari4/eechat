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

## 2. RAG (Knowledge Base) Pipeline

This pipeline integrates document retrieval to provide context-aware responses based on user-uploaded documents.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER INPUT WITH DOCS                          │
│        (User asks question + Knowledge base enabled)             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              FRONTEND - KNOWLEDGE BASE CHECK                     │
│  • Checks if knowledge base is enabled for session              │
│  • Prepares query for document retrieval                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              VECTOR STORE QUERY                                  │
│  • /packages/rag/src/index.ts                                    │
│  • Converts question to embeddings                               │
│  • Searches vector database for similar documents                │
│  • Retrieves top-k most relevant document chunks                 │
│                                                                   │
│  Query: "What are the project requirements?"                     │
│  Returns: [                                                       │
│    { id: "doc1", content: "...", score: 0.95 },                  │
│    { id: "doc2", content: "...", score: 0.87 },                  │
│    { id: "doc3", content: "...", score: 0.82 }                   │
│  ]                                                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              CONTROLLER - CHAT REQUEST                           │
│  • /electron/server/app/controller/chat.js                       │
│  • Receives: { model, messages, sessionId, docs }                │
│  • docs contains:                                                │
│    - matches: retrieved documents                                │
│    - query: user's question                                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              CHAT SERVICE                                        │
│  • Saves user message to database                                │
│  • Passes docs to LLM service                                    │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              PROMPT BUILDING WITH RAG LAYER                      │
│  • /electron/server/app/service/prompt.js                        │
│  • Method: buildSystemPrompt()                                   │
│  • Calls: buildDocsPrompt(docs, question, isChinese)            │
│                                                                   │
│  Layer 1: Base System Prompt                                     │
│    "You are a helpful assistant"                                 │
│                                                                   │
│  Layer 2: RAG Context (buildDocsPrompt)                          │
│    CHINESE VERSION:                                              │
│    "#背景#                                                        │
│     你是一名经验专业的知识库助手...                               │
│                                                                   │
│     #资料#                                                        │
│     [JSON with retrieved documents]                              │
│                                                                   │
│     #问题#                                                        │
│     What are the project requirements?"                          │
│                                                                   │
│    ENGLISH VERSION:                                              │
│    "You are a helpful assistant with access to context:          │
│     <context>[documents]</context>                               │
│     Answer using only the information from context.              │
│     Question: What are the project requirements?"                │
│                                                                   │
│  Final Prompt:                                                   │
│    systemPrompt + "\n\n" + docsPrompt                            │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              MESSAGE FORMATTING                                  │
│  • Create message array:                                         │
│    [                                                              │
│      {                                                            │
│        role: 'system',                                           │
│        content: <systemPrompt + RAG prompt>                      │
│      },                                                           │
│      {                                                            │
│        role: 'user',                                             │
│        content: "What are the project requirements?"             │
│      }                                                            │
│    ]                                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM SERVICE                                         │
│  • /electron/server/app/service/llm/common.js                    │
│  • Creates API request with enhanced system prompt               │
│  • Sends to LLM provider                                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM PROCESSES RAG CONTEXT                           │
│  • LLM receives both system prompt and documents                 │
│  • Analyzes retrieved documents                                  │
│  • Formulates answer based on document content                   │
│  • Includes citations (if Chinese prompt used)                   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              RESPONSE WITH CITATIONS                             │
│  • Streaming response includes:                                  │
│    1. Answer content                                             │
│    2. Citation directives (Chinese version):                     │
│       :::docs{.docs-block}                                       │
│       [{"id": "doc1", "title": "requirements.pdf"}]              │
│       :::                                                         │
│    3. Inline citations:                                          │
│       :::{.docs-inline}[{"id": "doc1", ...}]:::                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              FRONTEND RENDERING                                  │
│  • Parses citation directives                                    │
│  • Renders clickable document references                         │
│  • Links citations to source documents                           │
│  • Displays answer with source attribution                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              SAVE RESPONSE                                       │
│  • Complete response saved to database                           │
│  • Including citation markup                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow Example

**Input:**
```javascript
{
  model: { id: "deepseek-chat", provider_id: "deepseek" },
  messages: [
    { role: "user", content: "What are the project deadlines?" }
  ],
  sessionId: "abc123",
  docs: {
    query: "What are the project deadlines?",
    matches: [
      {
        id: "doc1",
        title: "Project_Plan.pdf",
        content: "The project deadline is December 31, 2024. Phase 1 must be completed by October 15.",
        score: 0.95
      },
      {
        id: "doc2",
        title: "Timeline.xlsx",
        content: "Key milestones: Q3 planning, Q4 execution, Year-end delivery.",
        score: 0.87
      }
    ]
  }
}
```

**System Prompt Built (Chinese):**
```
You are a helpful assistant

#背景#
你是一名经验专业的知识库助手，你的任务是根据以下资料，简洁、专业地回答用户问题。

#资料#
[{"id":"doc1","title":"Project_Plan.pdf","content":"The project deadline is December 31, 2024..."}]

#问题#
What are the project deadlines?

#输出#
:::docs{.docs-block}
[{"id": "文档id", "title":"文档title"}]
:::
你的回答内容
```

**LLM Response:**
```
:::docs{.docs-block}
[{"id": "doc1", "title":"Project_Plan.pdf"}]
:::

根据知识库搜索结果，项目截止日期如下：

1. **最终交付日期**: 2024年12月31日:::{.docs-inline}[{"id": "doc1", "title":"Project_Plan.pdf"}]:::
2. **第一阶段完成**: 2024年10月15日必须完成:::{.docs-inline}[{"id": "doc1", "title":"Project_Plan.pdf"}]:::

关键里程碑包括第三季度规划、第四季度执行和年底交付。:::{.docs-inline}[{"id": "doc2", "title":"Timeline.xlsx"}]:::
```

**Key Differences from Standard Pipeline:**

1. **Additional Input:** Document retrieval results (`docs` object)
2. **Enhanced System Prompt:** Includes RAG context and citation instructions
3. **Structured Response:** Contains custom markdown directives for citations
4. **Source Attribution:** Response includes references to source documents

---

