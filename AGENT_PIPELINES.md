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

## 3. MCP Tool Integration Pipeline

This pipeline enables the AI to use external tools through the Model Context Protocol, allowing function calling and tool execution.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                  USER INPUT WITH TOOL NEED                       │
│           (User asks question requiring tool use)                │
│           "What files are in my project directory?"              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              FRONTEND - CHECK AVAILABLE TOOLS                    │
│  • Retrieves MCP servers configured for session                 │
│  • Gets list of available tools                                  │
│  • Sends tools metadata with request                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              CONTROLLER - RECEIVES REQUEST WITH TOOLS            │
│  • /electron/server/app/controller/chat.js                       │
│  • Receives: { model, messages, sessionId, tools }               │
│  • tools: [ { name, description, parameters } ]                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              PROMPT BUILDING WITH TOOL LAYER                     │
│  • /electron/server/app/service/prompt.js                        │
│  • Method: buildSystemPrompt()                                   │
│  • Calls: buildToolsPrompt(tools, isChinese)                     │
│                                                                   │
│  Layer 1: Base System Prompt                                     │
│    "You are a helpful assistant"                                 │
│                                                                   │
│  Layer 2: Tool Instructions (buildToolsPrompt)                   │
│    CHINESE:                                                      │
│    "你可以使用以下工具来辅助完成任务：                           │
│     1. read_file: Reads a file from the filesystem              │
│     2. list_directory: Lists files in a directory                │
│     3. execute_command: Executes a shell command                 │
│                                                                   │
│     当你需要使用工具时，请使用以下格式：                         │
│     <tool>                                                        │
│       工具名称: [工具名称]                                        │
│       参数: [参数JSON格式]                                        │
│     </tool>"                                                      │
│                                                                   │
│  Final Prompt:                                                   │
│    systemPrompt + "\n\n" + toolsPrompt                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              CONVERT MCP TOOLS TO OPENAI FORMAT                  │
│  • /electron/server/app/service/tools.js                         │
│  • Method: convertMcpToolsToOpenaiTools()                        │
│  • Converts MCP tool definitions to OpenAI function format:      │
│    {                                                              │
│      type: "function",                                           │
│      function: {                                                 │
│        name: "list_directory",                                   │
│        description: "Lists files in a directory",                │
│        parameters: { type: "object", properties: {...} }         │
│      }                                                            │
│    }                                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM API CALL WITH TOOLS                             │
│  • /electron/server/app/service/llm/common.js                    │
│  • Adds tools to request parameters:                             │
│    {                                                              │
│      model: model_id,                                            │
│      messages: messagesWithSystemPrompt,                         │
│      stream: true,                                               │
│      tools: convertedTools,                                      │
│      temperature: ...,                                           │
│      ...                                                          │
│    }                                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM DECIDES TO USE TOOL                             │
│  • LLM analyzes user request                                     │
│  • Determines list_directory tool is needed                      │
│  • Returns tool_call in response:                                │
│    {                                                              │
│      id: "call_123",                                             │
│      type: "function",                                           │
│      function: {                                                 │
│        name: "list_directory",                                   │
│        arguments: '{"path": "/project"}'                         │
│      }                                                            │
│    }                                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              STREAM HANDLING - TOOL CALL DETECTION               │
│  • /electron/server/app/service/chat.js                          │
│  • Method: handleStream()                                        │
│  • ToolCallMerger accumulates tool call chunks                   │
│  • When complete tool call detected:                             │
│    toolCallMerger.handleChunk() returns complete tool_calls      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              EXECUTE TOOL                                        │
│  • Method: handleRunToolCall(toolFunctions)                      │
│  • For each tool call:                                           │
│    1. Extract tool name and arguments                            │
│    2. Call: ctx.service.tools.runTools(name, args)               │
│    3. MCP server executes the tool                               │
│    4. Returns result                                             │
│                                                                   │
│  Example:                                                         │
│    runTools("list_directory", '{"path": "/project"}')            │
│    Result: ["file1.js", "file2.py", "README.md"]                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              FORMAT TOOL RESULT                                  │
│  • Creates standardized message with result:                     │
│    {                                                              │
│      type: 'mcp',                                                │
│      id: 'call_123',                                             │
│      name: 'list_directory',                                     │
│      arguments: '{"path": "/project"}',                          │
│      result: ["file1.js", "file2.py", "README.md"]               │
│    }                                                              │
│  • Converts to directive format for display                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              SEND TOOL RESULT TO FRONTEND                        │
│  • Method: sendAndSaveToolCall()                                 │
│  • Wraps result in tool_call directive:                          │
│    :::tool_call{.tool-call-block}                                │
│    {                                                              │
│      "name": "list_directory",                                   │
│      "arguments": {"path": "/project"},                          │
│      "result": ["file1.js", "file2.py", "README.md"]             │
│    }                                                              │
│    :::                                                            │
│  • Streams to client                                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              RECURSIVE CHAT WITH TOOL RESULT                     │
│  • Add tool result to messages:                                  │
│    messages.push({                                               │
│      role: 'assistant',                                          │
│      content: <formatted tool result>                            │
│    })                                                             │
│  • Call LLM service again with updated messages                  │
│  • LLM now has tool result to formulate final answer             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              LLM FINAL RESPONSE WITH TOOL DATA                   │
│  • LLM processes tool result                                     │
│  • Generates natural language response:                          │
│    "Your project directory contains 3 files:                     │
│     - file1.js                                                    │
│     - file2.py                                                    │
│     - README.md"                                                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              STREAM FINAL RESPONSE                               │
│  • Streams final answer to frontend                              │
│  • Saves complete conversation to database                       │
│  • Including tool call and result                                │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow Example

**Input:**
```javascript
{
  model: { id: "deepseek-chat", provider_id: "deepseek" },
  messages: [
    { role: "user", content: "List all files in /project directory" }
  ],
  sessionId: "abc123",
  tools: [
    {
      name: "list_directory",
      description: "Lists files in a directory",
      parameters: {
        type: "object",
        properties: {
          path: { type: "string", description: "Directory path" }
        }
      }
    }
  ]
}
```

**System Prompt Built:**
```
You are a helpful assistant

你可以使用以下工具来辅助完成任务：

1. list_directory: Lists files in a directory

当你需要使用工具时，请使用以下格式：
<tool>
  工具名称: [工具名称]
  参数: [参数JSON格式]
</tool>
```

**LLM Tool Call:**
```javascript
{
  id: "call_abc123",
  type: "function",
  function: {
    name: "list_directory",
    arguments: '{"path": "/project"}'
  }
}
```

**Tool Execution Result:**
```javascript
["src/", "docs/", "package.json", "README.md", "tsconfig.json"]
```

**Tool Result Sent to LLM:**
```javascript
{
  role: "assistant",
  content: ":::tool_call{.tool-call-block}\n{\"name\":\"list_directory\",\"arguments\":{\"path\":\"/project\"},\"result\":[\"src/\",\"docs/\",\"package.json\",\"README.md\",\"tsconfig.json\"]}\n:::"
}
```

**Final LLM Response:**
```
Based on the directory listing, your /project directory contains:

**Directories:**
- src/
- docs/

**Files:**
- package.json
- README.md
- tsconfig.json
```

**Key Features:**

1. **Tool Call Detection:** ToolCallMerger accumulates streaming chunks
2. **Recursive Execution:** After tool execution, conversation continues with result
3. **Structured Output:** Tool results formatted with custom directives
4. **Multi-Tool Support:** Can execute multiple tools in sequence
5. **Error Handling:** Tool execution errors returned to LLM for handling

---

## 4. Session Summary Generation Pipeline

This specialized pipeline generates concise titles for chat sessions based on conversation content.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                  TRIGGER: SESSION TITLE UPDATE                   │
│            (User requests summary or auto-generated)             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              CONTROLLER - SUMMARY REQUEST                        │
│  • /electron/server/app/controller/chat.js                       │
│  • Method: summary()                                             │
│  • Receives: { model, messages, sessionId }                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              CHAT SERVICE - BUILD SUMMARY PROMPT                 │
│  • /electron/server/app/service/chat.js                          │
│  • Method: summary()                                             │
│  • Concatenates all messages into string                         │
│  • Creates specialized prompt                                    │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              SUMMARY PROMPT TEMPLATE                             │
│  Prompt:                                                         │
│  {                                                                │
│    role: 'user',                                                 │
│    content: `                                                     │
│我想让你充当对话标题生成器。我将向你提供对话内容，你将生成一个吸 │
│引人的标题。请严格遵循以下规则：                                  │
│                                                                   │
│1. 请保持标题简洁，不超过 10 个字，并确保保持其含义。             │
│2. 标题内容不能包含标点符号和特殊符号。                           │
│3. 答复时直接给出结果, 无需思考过程。                             │
│4. 答复时要利用对话的语言类型, 如对话内容为英语则生成英语标题     │
│5. 标题内容不能为空。                                             │
│6. 标题的开头必须使用适合当前对话内容的 emoji。                   │
│7. 不要以"标题："开头。                                           │
│                                                                   │
│我的第一个对话内容是： ${messagesStr}                             │
│    `                                                              │
│  }                                                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              SEND TO LLM (NON-STREAMING)                         │
│  • Uses chatNoStream() method                                    │
│  • No streaming for summary generation                           │
│  • Fast, single response                                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              POST-PROCESSING                                     │
│  • Remove reasoning tags if present:                             │
│    pattern = /<think>[\s\S]*?<\/think>/g                         │
│    res = res.replace(pattern, '').trim()                         │
│  • Ensure title meets requirements                               │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              UPDATE SESSION                                      │
│  • Updates ChatSession.title in database                         │
│  • Returns updated session                                       │
└─────────────────────────────────────────────────────────────────┘
```

### Example

**Input Messages:**
```
user: "What is machine learning?"
assistant: "Machine learning is a subset of AI..."
user: "How does it work?"
assistant: "It works by training models on data..."
```

**Summary Prompt:**
```
我想让你充当对话标题生成器...

我的第一个对话内容是：
user: What is machine learning?
assistant: Machine learning is a subset of AI...
user: How does it work?
assistant: It works by training models on data...
```

**Generated Title:**
```
🤖 Machine Learning Basics
```

**Key Features:**

1. **Concise:** Maximum 10 characters (Chinese/English adaptive)
2. **Emoji Prefixed:** Contextual emoji based on content
3. **No Thinking Process:** Direct result without reasoning
4. **Language Adaptive:** Matches conversation language
5. **Clean Output:** Removes thinking tags and formatting

---

## 5. Multi-Provider Pipeline

This pipeline abstracts different LLM providers behind a common interface.

### Supported Providers

```
┌────────────────────────────────────────────────────────────────┐
│                       PROVIDER SELECTION                        │
│                                                                 │
│  • OpenAI        → /service/llm/openai.js                      │
│  • DeepSeek      → /service/llm/common.js (DeepseekService)    │
│  • Anthropic     → /service/llm/anthropic.js                   │
│  • Google        → /service/llm/gemini.js                      │
│  • Ollama (Local)→ /service/ollama.js                          │
│  • Custom        → /service/llm/custom.js                      │
└────────────────────────────────────────────────────────────────┘
```

### Provider Abstraction Flow

```
USER REQUEST
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│  FRONTEND - SELECT PROVIDER & MODEL                              │
│  • User chooses: "deepseek:deepseek-chat"                        │
│  • Or: "openai:gpt-4"                                            │
│  • Or: "anthropic:claude-3-opus"                                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  BACKEND - PROVIDER ROUTING                                      │
│  • Parse provider_id from model                                  │
│  • Load provider configuration (API key, base URL)               │
│  • Select appropriate LLM service                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │               │
          ┌─────────▼────┐   ┌─────▼──────────┐
          │   OpenAI     │   │   DeepSeek     │
          │   Service    │   │   Service      │
          └─────────┬────┘   └─────┬──────────┘
                    │               │
          ┌─────────▼────┐   ┌─────▼──────────┐
          │  Anthropic   │   │    Gemini      │
          │   Service    │   │   Service      │
          └─────────┬────┘   └─────┬──────────┘
                    │               │
                    └───────┬───────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  COMMON INTERFACE METHODS                                        │
│  • createClient(config)                                          │
│  • testConnection(config, model)                                 │
│  • chat(model, messages, config, settings, tools, docs)          │
│  • chatNoStream(messages, model, provider_id)                    │
│  • listModels()                                                   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  PROVIDER-SPECIFIC LOGIC                                         │
│  • OpenAI: Standard OpenAI API format                            │
│  • DeepSeek: Merges consecutive same-role messages               │
│  • Anthropic: Converts to Claude API format                      │
│  • Gemini: Converts to Google AI format                          │
│  • Ollama: Local model inference                                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  UNIFIED STREAMING RESPONSE                                      │
│  • All providers return streaming format                         │
│  • handleStream() processes uniformly                            │
│  • Same frontend rendering regardless of provider                │
└─────────────────────────────────────────────────────────────────┘
```

### Provider-Specific Adaptations

**DeepSeek Special Handling:**
```javascript
// Merges consecutive same-role messages (DeepSeek requirement)
if (messages[i].role === currentMessage.role) {
  currentMessage.content += '\n' + messages[i].content
}

// Removes reasoning_content field
if (typeof messages[i].reasoning_content != 'undefined') {
  delete messages[i].reasoning_content
}
```

**Anthropic Special Handling:**
```javascript
// Converts OpenAI format to Claude format
// Maps tool calls to Claude's tool use format
```

**Gemini Special Handling:**
```javascript
// Converts to Google AI API format
// Handles Gemini-specific parameters
```

---

## 6. Streaming Response Pipeline

This is the core real-time response delivery mechanism used across all pipelines.

### Stream Processing

```
┌─────────────────────────────────────────────────────────────────┐
│  LLM PROVIDER RETURNS STREAM                                     │
│  • ReadableStream of chunks                                      │
│  • Each chunk contains partial response                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  SET STREAMING HEADERS                                           │
│  ctx.set({                                                        │
│    'Content-Type': 'text/event-stream;charset=utf-8',            │
│    'Cache-Control': 'no-cache',                                  │
│    Connection: 'keep-alive'                                      │
│  })                                                               │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  CHUNK ITERATION LOOP                                            │
│  for await (const chunk of stream) {                             │
│    // Process each chunk                                         │
│  }                                                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────┴────────┐
                    │                │
          ┌─────────▼────────┐  ┌───▼──────────────┐
          │  REASONING       │  │  TOOL CALL       │
          │  CONTENT CHECK   │  │  DETECTION       │
          └─────────┬────────┘  └───┬──────────────┘
                    │                │
                    │    ┌───────────▼──────────┐
                    │    │  TOOL CALL MERGER    │
                    │    │  • ToolCallMerger    │
                    │    │  • Accumulates       │
                    │    │  • Detects complete  │
                    │    └───┬──────────────────┘
                    │        │
                    │        ▼
                    │   [TOOL EXECUTION BRANCH]
                    │        │
                    │        ▼
                    │   [RECURSIVE CHAT]
                    │
          ┌─────────▼────────┐
          │  REGULAR CONTENT │
          │  PROCESSING      │
          └─────────┬────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────┐
│  WRITE CHUNK TO RESPONSE                                         │
│  ctx.res.write(JSON.stringify(chunk) + '\n')                     │
│  • Sends immediately to client                                   │
│  • No buffering                                                   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  ACCUMULATE CONTENT                                              │
│  assistantMessage += content                                     │
│  • Builds complete response                                      │
│  • For database storage                                          │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  CHECK RESPONSE STATUS                                           │
│  if (ctx.res.writableEnded) {                                    │
│    break  // Stop if connection closed                           │
│  }                                                                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    [LOOP CONTINUES]
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  STREAM COMPLETE                                                 │
│  • Save accumulated message to database                          │
│  • End response: ctx.res.end()                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Chunk Format

**Regular Content Chunk:**
```javascript
{
  choices: [{
    delta: {
      content: "token text"
    },
    finish_reason: null,
    index: 0
  }]
}
```

**Reasoning Content Chunk (o1, DeepSeek R1, QwQ):**
```javascript
{
  choices: [{
    delta: {
      reasoning_content: "thinking process..."
    },
    finish_reason: null,
    index: 0
  }]
}
```

**Tool Call Chunk:**
```javascript
{
  choices: [{
    delta: {
      tool_calls: [{
        index: 0,
        id: "call_123",
        type: "function",
        function: {
          name: "tool_name",
          arguments: "{partial json"
        }
      }]
    },
    finish_reason: null,
    index: 0
  }]
}
```

**Final Chunk:**
```javascript
{
  choices: [{
    delta: {},
    finish_reason: "stop",  // or "tool_calls", "length", etc.
    index: 0
  }]
}
```

---

## Pipeline Combinations

### Complex Scenarios

Pipelines can be combined for advanced use cases:

#### **RAG + MCP Tools + Streaming**

```
USER: "Based on my documentation, create a summary file"
  │
  ▼
[RAG Pipeline: Retrieve relevant docs]
  │
  ▼
[Prompt Building: systemPrompt + docsPrompt + toolsPrompt]
  │
  ▼
[LLM: Analyzes docs + Decides to use write_file tool]
  │
  ▼
[Tool Pipeline: Executes write_file with summary]
  │
  ▼
[Recursive Chat: LLM confirms file created]
  │
  ▼
[Streaming: Real-time response to user]
```

#### **Multi-Provider + Custom Prompts + RAG**

```
USER: Selects Claude Opus + Custom system prompt + Knowledge base
  │
  ▼
[Provider Selection: Anthropic service]
  │
  ▼
[Prompt Building: customPrompt + systemPrompt + docsPrompt]
  │
  ▼
[Format Conversion: OpenAI → Claude API format]
  │
  ▼
[Claude API: Processes with context]
  │
  ▼
[Response: Streams back through unified interface]
```

---

## Error Handling Across Pipelines

### Stream Error Handler

```javascript
async handleStreamError(error, ctx) {
  if (ctx.res.writableEnded) {
    return  // Already closed
  }

  ctx.set({
    'Content-Type': 'text/event-stream;charset=utf-8',
    'Cache-Control': 'no-cache',
    Connection: 'keep-alive'
  })

  ctx.res.statusCode = 200

  const errorChunk = {
    choices: [{
      delta: {
        content: error.message
      },
      finish_reason: 'stop',
      index: 0
    }]
  }

  ctx.res.write(JSON.stringify(errorChunk) + '\n')
  ctx.res.end()
}
```

### Common Error Scenarios

1. **API Key Invalid:** 401 error → "Authentication failed"
2. **Rate Limit:** 429 error → "Rate limit exceeded"
3. **Model Not Found:** 404 error → "Model not available"
4. **Tool Execution Failed:** Returns error to LLM for handling
5. **Stream Interrupted:** Graceful cleanup, saves partial response

---

## Performance Characteristics

| Pipeline | Latency | Complexity | Token Usage |
|----------|---------|------------|-------------|
| Standard Chat | Low | Simple | Baseline |
| RAG | Medium | Moderate | +20-50% (context) |
| MCP Tools | High | Complex | +10-30% (tool calls) |
| RAG + Tools | Very High | Very Complex | +30-80% |
| Summary | Low | Simple | Minimal |
| Multi-Provider | Varies | Moderate | Provider-dependent |

---

*End of Agent Pipelines Documentation*

