# Agent Workspace — 开发规范 v1.0

> **规范名称**：Agent Workspace。本规范定义"Agent + 网页工作台"协作产品的接口、协议与约束，是可复用的商用级标准。
>
> **文档定位**：本文档分为两层：
> - **规范层**（第 1–7 节）：所有 Agent Workspace skill 必须遵守的接口、协议、约束，不得自行裁减。
> - **示例层**（第 8 节）：以"资料入库 Skill"为参考实现，展示规范落地方式。
>
> 新开发者应先读第 0 节快速上手，再按规范层逐节实现，最后参考示例层。

---

## 0. Quick Start（从零跑通空 Skill）

**前置条件**

| 依赖 | 版本要求 |
|------|---------|
| Node.js | ≥ 20.0.0 |
| pnpm | ≥ 9.0.0 |
| Claude Desktop / Claude Code | 已配置 MCP 功能 |

**10 步跑通**

```bash
# 1. 克隆脚手架
git clone https://github.com/your-org/data-ingest-skill
cd data-ingest-skill

# 2. 安装依赖
pnpm install

# 3. 复制环境变量
cp .env.example .env
# .env 内容：
# SKILL_PORT=3462
# UI_PORT=3461
# DATA_DIR=./server/db

# 4. 启动 MCP Server（同时暴露 HTTP REST API）
pnpm dev:server
# 输出：MCP listening on stdio | HTTP listening on http://localhost:3462

# 5. 启动 UI Workspace
pnpm dev:ui
# 输出：UI ready on http://localhost:3461

# 6. 在 claude_desktop_config.json 注册 MCP Server
# （详见第 1.3 节）

# 7. 重启 Claude Desktop

# 8. 在 Claude 中输入：把这段关于 OpenAI 的信息整理入库。
# 预期：Claude 调用 init_session，返回 UI 地址 http://localhost:3461?session=session_a1b2c3

# 9. 打开 http://localhost:3461?session=session_a1b2c3
# 预期：UI 展示已提取的结构化字段（companyName、productName 等）

# 10. 验证联通
pnpm test:integration
# 预期：6 项 smoke test 全部 PASS
```

---

## 1. 架构规范

### 1.1 整体架构

```
Agent (Claude)
    │
    │  MCP Protocol (stdio)
    ▼
MCP + HTTP Server                     端口：3462
    │                  │
    │ MCP tools        │ REST API
    ▼                  ▼
State Store      UI Workspace          端口：3461
(本地文件)        (浏览器)
    │                  │
    └──────────────────┘
         共享同一份数据
```

### 1.2 职责边界（强制）

| 组件 | 允许做 | 禁止做 |
|------|--------|--------|
| Agent | 提取信息、推理判断、决策确认 | 直接操作 DOM、轮询 UI 状态 |
| MCP Server | 管理 session/state/log，暴露工具和 REST | 执行 LLM 推理、直接返回 UI 渲染数据 |
| UI | 展示 state、接受用户编辑、提交 patch | 直接写 database、触发 commit/rollback |
| State Store | 持久化 session 数据 | 校验业务逻辑 |

### 1.3 MCP Server 注册格式

在 `~/.claude/claude_desktop_config.json` 中添加：

```json
{
  "mcpServers": {
    "data-ingest-skill": {
      "command": "node",
      "args": ["/Users/dev/skills/data-ingest-skill/server/dist/index.js"],
      "env": {
        "SKILL_PORT": "3462",
        "UI_PORT": "3461",
        "DATA_DIR": "/Users/dev/skills/data-ingest-skill/server/db"
      }
    }
  }
}
```

### 1.4 端口约定

| 用途 | 默认端口 | 可通过环境变量覆盖 |
|------|---------|-----------------|
| MCP Server / REST API | 3462 | `SKILL_PORT` |
| UI Workspace | 3461 | `UI_PORT` |

同一台机器运行多个 skill 时，各 skill 须使用不同端口，在 `.env` 中显式配置。

---

## 2. 必须实现的 MCP Tools

所有 skill 必须实现以下 6 个核心工具。工具名称、输入输出结构、错误格式不得修改。Skill 可在此基础上增加业务专属工具。

### 2.1 工具清单

| 工具名 | 调用方 | 用途 |
|--------|--------|------|
| `init_session` | Agent | 创建 session，返回 UI 地址 |
| `preview_record` | Agent | 将 record 存入 draft，触发 UI 展示 |
| `get_state` | Agent | 读取最新 state（含用户编辑） |
| `update_state` | UI（via REST） | 提交用户编辑的 patch |
| `commit_record` | Agent | 用户确认后写入数据库 |
| `rollback_state` | Agent | 回滚到指定 patch 之前的状态 |

### 2.2 通用错误响应格式

所有工具在出错时必须返回以下结构：

```json
{
  "error": {
    "code": "SESSION_NOT_FOUND",
    "message": "Session session_a1b2c3 does not exist.",
    "field": null
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | string | 机器可读错误码，见第 2.9 节 |
| `message` | string | 人类可读描述，英文 |
| `field` | string \| null | 输入校验错误时指向具体字段，否则为 null |

### 2.3 init_session

**用途**：创建新 session，Agent 启动 skill 后必须首先调用。

**输入**

```json
{
  "userId": "dev@example.com"
}
```

| 字段 | 类型 | 必填 | 约束 |
|------|------|------|------|
| `userId` | string | 是 | 1–64 字符 |

**成功输出（HTTP 200）**

```json
{
  "sessionId": "session_a1b2c3",
  "uiUrl": "http://localhost:3461?session=session_a1b2c3",
  "status": "init",
  "createdAt": "2026-06-17T10:00:00Z"
}
```

**错误输出**

| code | HTTP | 触发条件 |
|------|------|---------|
| `INVALID_INPUT` | 400 | `userId` 缺失或超长 |
| `INTERNAL_ERROR` | 500 | 文件系统写入失败 |

---

### 2.4 preview_record

**用途**：Agent 完成信息提取后，将 record 存入 session draft，UI 开始展示。

**输入**

```json
{
  "sessionId": "session_a1b2c3",
  "record": {
    "companyName": "OpenAI",
    "productName": "ChatGPT",
    "category": "AI Assistant",
    "description": "A conversational AI product by OpenAI, launched in November 2022.",
    "tags": ["AI", "agent", "productivity"],
    "sourceText": "OpenAI 于 2022 年 11 月推出了 ChatGPT，首月用户破亿，基于 GPT-4，定位对话式 AI 助手。",
    "sourceUrl": "https://openai.com/chatgpt",
    "uncertainFields": ["category"]
  }
}
```

| 字段 | 类型 | 必填 | 约束 |
|------|------|------|------|
| `sessionId` | string | 是 | 必须是已存在的 session |
| `record` | object | 是 | 须符合该 skill 的 record.schema.json |

**成功输出（HTTP 200）**

```json
{
  "draftId": "draft_001",
  "record": {
    "id": "draft_001",
    "companyName": "OpenAI",
    "productName": "ChatGPT",
    "category": "AI Assistant",
    "description": "A conversational AI product by OpenAI, launched in November 2022.",
    "tags": ["AI", "agent", "productivity"],
    "sourceText": "OpenAI 于 2022 年 11 月推出了 ChatGPT，首月用户破亿，基于 GPT-4，定位对话式 AI 助手。",
    "sourceUrl": "https://openai.com/chatgpt",
    "uncertainFields": ["category"],
    "status": "draft",
    "createdAt": "2026-06-17T10:01:00Z",
    "updatedAt": "2026-06-17T10:01:00Z"
  },
  "uiState": {
    "mode": "editing",
    "editableFields": ["companyName", "productName", "category", "description", "tags", "sourceUrl"],
    "highlightFields": ["category"]
  }
}
```

| 字段 | 说明 |
|------|------|
| `editableFields` | UI 中允许用户修改的字段列表 |
| `highlightFields` | Agent 标记不确定、需用户重点确认的字段（黄色高亮） |

**错误输出**

| code | HTTP | 触发条件 |
|------|------|---------|
| `SESSION_NOT_FOUND` | 404 | sessionId 不存在 |
| `SESSION_ALREADY_COMMITTED` | 409 | 该 session 已 committed，不能再 preview |
| `INVALID_RECORD` | 422 | record 不符合 schema |

---

### 2.5 get_state

**用途**：Agent 读取当前 session 的最新状态，包含用户在 UI 中的所有编辑。用户在 chat 告知"改完了"后调用。

**输入**

```json
{
  "sessionId": "session_a1b2c3"
}
```

**成功输出（HTTP 200）**

```json
{
  "sessionId": "session_a1b2c3",
  "status": "editing",
  "currentRecord": {
    "id": "draft_001",
    "companyName": "OpenAI",
    "productName": "ChatGPT",
    "category": "Developer Tool",
    "description": "A conversational AI product by OpenAI, launched in November 2022. Used by 100M+ users.",
    "tags": ["AI", "LLM", "productivity"],
    "sourceText": "OpenAI 于 2022 年 11 月推出了 ChatGPT，首月用户破亿，基于 GPT-4，定位对话式 AI 助手。",
    "sourceUrl": "https://openai.com/chatgpt",
    "uncertainFields": [],
    "status": "draft",
    "createdAt": "2026-06-17T10:01:00Z",
    "updatedAt": "2026-06-17T10:05:00Z"
  },
  "patches": [
    {
      "patchId": "patch_001",
      "type": "field.update",
      "field": "category",
      "before": "AI Assistant",
      "after": "Developer Tool",
      "source": "user",
      "createdAt": "2026-06-17T10:03:00Z"
    },
    {
      "patchId": "patch_002",
      "type": "field.update",
      "field": "description",
      "before": "A conversational AI product by OpenAI, launched in November 2022.",
      "after": "A conversational AI product by OpenAI, launched in November 2022. Used by 100M+ users.",
      "source": "user",
      "createdAt": "2026-06-17T10:04:00Z"
    },
    {
      "patchId": "patch_003",
      "type": "tag.remove",
      "field": "tags",
      "before": "agent",
      "after": null,
      "source": "user",
      "createdAt": "2026-06-17T10:04:30Z"
    },
    {
      "patchId": "patch_004",
      "type": "tag.add",
      "field": "tags",
      "before": null,
      "after": "LLM",
      "source": "user",
      "createdAt": "2026-06-17T10:04:45Z"
    }
  ],
  "operationLogs": [
    {
      "logId": "log_001",
      "actor": "agent",
      "action": "init_session",
      "inputSummary": "userId: dev@example.com",
      "outputSummary": "session_a1b2c3 created",
      "createdAt": "2026-06-17T10:00:00Z"
    },
    {
      "logId": "log_002",
      "actor": "agent",
      "action": "preview_record",
      "inputSummary": "draft_001, 7 fields, 1 uncertain (category)",
      "outputSummary": "draft created, category highlighted",
      "createdAt": "2026-06-17T10:01:00Z"
    },
    {
      "logId": "log_003",
      "actor": "user",
      "action": "user.edit",
      "inputSummary": "4 patches submitted via UI",
      "outputSummary": "category, description, tags updated",
      "createdAt": "2026-06-17T10:05:00Z"
    }
  ],
  "updatedAt": "2026-06-17T10:05:00Z"
}
```

`currentRecord` 是原始 draft 应用所有 patches 后的合并结果，Agent 直接使用此字段，无需自行合并。

**错误输出**

| code | HTTP | 触发条件 |
|------|------|---------|
| `SESSION_NOT_FOUND` | 404 | sessionId 不存在 |

---

### 2.6 update_state

**用途**：UI 提交用户编辑的 patch，更新 session state。此工具由 UI 通过 REST 调用，Agent 不直接调用。

**输入**

```json
{
  "sessionId": "session_a1b2c3",
  "patch": {
    "type": "field.update",
    "recordId": "draft_001",
    "field": "category",
    "before": "AI Assistant",
    "after": "Developer Tool",
    "source": "user"
  }
}
```

| patch.type | 说明 | 必填子字段 |
|------------|------|-----------|
| `field.update` | 修改字段值 | `field`, `before`, `after` |
| `field.delete` | 清空字段值 | `field`, `before` |
| `tag.add` | 添加 tag | `field`（tag 数组字段名）, `after` |
| `tag.remove` | 移除 tag | `field`, `before` |

**成功输出（HTTP 200）**

```json
{
  "patchId": "patch_001",
  "state": {
    "sessionId": "session_a1b2c3",
    "status": "editing",
    "updatedAt": "2026-06-17T10:03:00Z"
  },
  "updatedRecord": {
    "id": "draft_001",
    "companyName": "OpenAI",
    "productName": "ChatGPT",
    "category": "Developer Tool",
    "description": "A conversational AI product by OpenAI, launched in November 2022.",
    "tags": ["AI", "agent", "productivity"],
    "sourceUrl": "https://openai.com/chatgpt",
    "uncertainFields": ["category"],
    "status": "draft"
  }
}
```

**错误输出**

| code | HTTP | 触发条件 |
|------|------|---------|
| `SESSION_NOT_FOUND` | 404 | sessionId 不存在 |
| `SESSION_NOT_EDITABLE` | 409 | status 不是 `editing` |
| `INVALID_PATCH` | 422 | patch 结构不合法 |
| `FIELD_NOT_EDITABLE` | 403 | 目标字段不在 editableFields 列表中 |

---

### 2.7 commit_record

**用途**：用户在 chat 中明确确认后，将 draft 写入数据库。`confirm` 必须为 `true`，否则拒绝执行。

**输入**

```json
{
  "sessionId": "session_a1b2c3",
  "draftId": "draft_001",
  "confirm": true
}
```

| 字段 | 类型 | 必填 | 约束 |
|------|------|------|------|
| `confirm` | boolean | 是 | 必须为 `true`，`false` 返回 400 |

**成功输出（HTTP 200）**

```json
{
  "status": "success",
  "recordId": "record_001",
  "operationLogId": "log_004",
  "committedAt": "2026-06-17T10:10:00Z"
}
```

**错误输出**

| code | HTTP | 触发条件 |
|------|------|---------|
| `SESSION_NOT_FOUND` | 404 | sessionId 不存在 |
| `DRAFT_NOT_FOUND` | 404 | draftId 不存在 |
| `CONFIRMATION_REQUIRED` | 400 | `confirm` 不为 `true` |
| `SESSION_ALREADY_COMMITTED` | 409 | 重复提交 |

---

### 2.8 rollback_state

**用途**：回滚到指定 patch 之前的状态。执行前 Agent 必须在 chat 中获得用户明确确认。

**输入**

```json
{
  "sessionId": "session_a1b2c3",
  "targetPatchId": "patch_001"
}
```

回滚后，`patch_001` 及其之后的所有 patch（`patch_002`、`patch_003`、`patch_004`）被撤销，currentRecord 恢复到 `patch_001` 之前的状态。

**成功输出（HTTP 200）**

```json
{
  "status": "rolled_back",
  "rolledBackTo": "patch_001",
  "removedPatchCount": 4,
  "state": {
    "sessionId": "session_a1b2c3",
    "status": "editing",
    "currentRecord": {
      "id": "draft_001",
      "companyName": "OpenAI",
      "productName": "ChatGPT",
      "category": "AI Assistant",
      "description": "A conversational AI product by OpenAI, launched in November 2022.",
      "tags": ["AI", "agent", "productivity"],
      "sourceUrl": "https://openai.com/chatgpt",
      "uncertainFields": ["category"],
      "status": "draft"
    },
    "updatedAt": "2026-06-17T10:08:00Z"
  }
}
```

**错误输出**

| code | HTTP | 触发条件 |
|------|------|---------|
| `SESSION_NOT_FOUND` | 404 | sessionId 不存在 |
| `PATCH_NOT_FOUND` | 404 | targetPatchId 不存在 |
| `SESSION_ALREADY_COMMITTED` | 409 | committed 状态不允许回滚 |

---

### 2.9 错误码清单

| code | 含义 |
|------|------|
| `INVALID_INPUT` | 输入字段缺失或格式错误 |
| `SESSION_NOT_FOUND` | sessionId 不存在 |
| `DRAFT_NOT_FOUND` | draftId 不存在 |
| `PATCH_NOT_FOUND` | patchId 不存在 |
| `FIELD_NOT_FOUND` | 字段名不存在于 record schema |
| `FIELD_NOT_EDITABLE` | 字段不在 editableFields 列表中 |
| `INVALID_RECORD` | record 不符合 schema 约束 |
| `INVALID_PATCH` | patch 结构不合法 |
| `INVALID_PATCH_TYPE` | patch.type 不在允许枚举中 |
| `SESSION_NOT_EDITABLE` | session 当前状态不允许编辑 |
| `SESSION_ALREADY_COMMITTED` | session 已提交，不可再修改 |
| `CONFIRMATION_REQUIRED` | 高危操作缺少 `confirm: true` |
| `INTERNAL_ERROR` | 服务器内部错误 |

---

## 3. 数据模型

### 3.1 Session

```json
{
  "sessionId": "session_a1b2c3",
  "userId": "dev@example.com",
  "status": "editing",
  "currentRecordId": "draft_001",
  "records": ["draft_001"],
  "patches": ["patch_001", "patch_002", "patch_003", "patch_004"],
  "operationLogs": ["log_001", "log_002", "log_003"],
  "createdAt": "2026-06-17T10:00:00Z",
  "updatedAt": "2026-06-17T10:05:00Z"
}
```

**status 状态机**

```
init ──► editing ──► committed
            │
            └──► rolled_back ──► editing
```

| 状态 | 允许操作 |
|------|---------|
| `init` | preview_record |
| `editing` | preview_record, get_state, update_state, rollback_state |
| `committed` | get_state（只读） |
| `rolled_back` | 自动切回 editing |

### 3.2 Record（通用字段）

每个 skill 的 record 须包含以下系统字段，业务字段在 record.schema.json 中自定义：

```json
{
  "id": "draft_001",
  "status": "draft",
  "uncertainFields": ["category"],
  "sourceText": "OpenAI 于 2022 年 11 月推出了 ChatGPT，首月用户破亿，基于 GPT-4，定位对话式 AI 助手。",
  "sourceUrl": "https://openai.com/chatgpt",
  "createdAt": "2026-06-17T10:01:00Z",
  "updatedAt": "2026-06-17T10:05:00Z"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | `draft_xxx`（提交后变为 `record_xxx`） |
| `status` | string | `draft` / `committed` |
| `uncertainFields` | string[] | Agent 标记不确定的字段名，UI 对这些字段高亮 |

### 3.3 Patch

```json
{
  "patchId": "patch_003",
  "sessionId": "session_a1b2c3",
  "recordId": "draft_001",
  "type": "tag.remove",
  "field": "tags",
  "before": "agent",
  "after": null,
  "source": "user",
  "createdAt": "2026-06-17T10:04:30Z"
}
```

### 3.4 Operation Log

```json
{
  "logId": "log_002",
  "sessionId": "session_a1b2c3",
  "actor": "agent",
  "action": "preview_record",
  "inputSummary": "draft_001, 7 fields, 1 uncertain (category)",
  "outputSummary": "draft created, category highlighted for user review",
  "createdAt": "2026-06-17T10:01:00Z"
}
```

| 字段 | 枚举值 |
|------|--------|
| `actor` | `user` / `agent` / `tool` / `system` |
| `action` | tool 名称，或 `user.edit` / `user.confirm` |

---

## 4. REST API 规范

MCP Server 在同一进程中暴露以下 HTTP 接口，专供 UI 调用。

**Base URL**：`http://localhost:3462`

**通用 Headers**

| Header | 值 | 必填 |
|--------|----|------|
| `Content-Type` | `application/json` | POST 请求必填 |

### 4.1 接口清单

| 方法 | 路径 | 用途 | 调用方 |
|------|------|------|--------|
| `GET` | `/state/:sessionId` | 获取最新 state | UI（轮询） |
| `POST` | `/update_state` | 提交 patch | UI |
| `GET` | `/logs/:sessionId` | 获取操作日志 | UI |
| `GET` | `/health` | 健康检查 | 监控 / Quick Start 验证 |

### 4.2 GET /state/session_a1b2c3

**成功（200）**：返回 Session 完整对象（见 3.1 节）。

**错误**

| HTTP | code | 触发条件 |
|------|------|---------|
| 404 | `SESSION_NOT_FOUND` | sessionId 不存在 |

### 4.3 POST /update_state

请求体：同 MCP tool `update_state` 输入（见 2.6 节）。

**成功（200）**：返回 `update_state` 成功输出。

**错误**：同 MCP tool `update_state` 错误表（见 2.6 节）。

### 4.4 GET /logs/session_a1b2c3

**成功（200）**

```json
{
  "sessionId": "session_a1b2c3",
  "logs": [
    {
      "logId": "log_001",
      "actor": "agent",
      "action": "init_session",
      "inputSummary": "userId: dev@example.com",
      "outputSummary": "session_a1b2c3 created",
      "createdAt": "2026-06-17T10:00:00Z"
    },
    {
      "logId": "log_002",
      "actor": "agent",
      "action": "preview_record",
      "inputSummary": "draft_001, 7 fields, 1 uncertain (category)",
      "outputSummary": "draft created, category highlighted",
      "createdAt": "2026-06-17T10:01:00Z"
    }
  ]
}
```

logs 按 `createdAt` 升序排列。

### 4.5 GET /health

**成功（200）**

```json
{
  "status": "ok",
  "version": "1.0.0",
  "uptime": 3612
}
```

---

## 5. Schema 规范

每个 skill 必须在 `schema/` 目录下维护以下三个 JSON Schema 文件。

### 5.1 record.schema.json

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["id", "status", "sourceText", "createdAt", "updatedAt"],
  "properties": {
    "id": { "type": "string", "pattern": "^(draft|record)_[a-z0-9]+$" },
    "status": { "type": "string", "enum": ["draft", "committed"] },
    "uncertainFields": {
      "type": "array",
      "items": { "type": "string" }
    },
    "sourceText": { "type": "string" },
    "sourceUrl": { "type": "string" },
    "createdAt": { "type": "string", "format": "date-time" },
    "updatedAt": { "type": "string", "format": "date-time" },
    "companyName": { "type": "string", "maxLength": 200 },
    "productName": { "type": "string", "maxLength": 200 },
    "category": {
      "type": "string",
      "enum": ["AI Assistant", "Developer Tool", "SaaS", "Consumer App", "Other"]
    },
    "description": { "type": "string", "maxLength": 1000 },
    "tags": {
      "type": "array",
      "items": { "type": "string", "maxLength": 50 },
      "maxItems": 10
    }
  },
  "additionalProperties": false
}
```

### 5.2 patch.schema.json

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["patchId", "sessionId", "recordId", "type", "source", "createdAt"],
  "properties": {
    "patchId": { "type": "string", "pattern": "^patch_[0-9]+$" },
    "sessionId": { "type": "string", "pattern": "^session_[a-z0-9]+$" },
    "recordId": { "type": "string", "pattern": "^(draft|record)_[0-9]+$" },
    "type": {
      "type": "string",
      "enum": ["field.update", "field.delete", "tag.add", "tag.remove"]
    },
    "field": { "type": "string" },
    "before": {},
    "after": {},
    "source": {
      "type": "string",
      "enum": ["user", "agent", "tool", "system"]
    },
    "createdAt": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 5.3 state.schema.json

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["sessionId", "userId", "status", "createdAt", "updatedAt"],
  "properties": {
    "sessionId": { "type": "string", "pattern": "^session_[a-z0-9]+$" },
    "userId": { "type": "string", "minLength": 1, "maxLength": 64 },
    "status": {
      "type": "string",
      "enum": ["init", "editing", "committed", "rolled_back"]
    },
    "currentRecordId": { "type": "string" },
    "records": { "type": "array", "items": { "type": "string" } },
    "patches": { "type": "array", "items": { "type": "string" } },
    "operationLogs": { "type": "array", "items": { "type": "string" } },
    "createdAt": { "type": "string", "format": "date-time" },
    "updatedAt": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 6. UI Workspace 规范

### 6.1 四区域布局（必须实现）

| 区域 | 内容 | 交互 |
|------|------|------|
| 输入来源区 | 原始文本或链接 | 只读 |
| 结构化编辑区 | record 字段表单 | 可编辑，修改即提交 patch |
| Preview 区 | 最终将写入的数据 | 只读，实时同步编辑区 |
| 操作日志区 | agent/user/tool 动作记录 | 只读，滚动 |

### 6.2 状态轮询

```ts
// 启动时从 URL 读取 sessionId
// 示例 URL：http://localhost:3461?session=session_a1b2c3
const sessionId = new URLSearchParams(location.search).get('session')
if (!sessionId) throw new Error('Missing session parameter in URL')

const POLL_INTERVAL_MS = 2000

setInterval(async () => {
  const res = await fetch(`http://localhost:3462/state/${sessionId}`)
  if (!res.ok) return // 静默忽略瞬时错误，不中断轮询
  const state = await res.json()
  renderUI(state)
}, POLL_INTERVAL_MS)
```

### 6.3 Patch 提交

```ts
async function submitPatch(patch: Omit<StatePatch, 'patchId' | 'sessionId' | 'createdAt'>) {
  const res = await fetch('http://localhost:3462/update_state', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ sessionId, patch })
  })
  if (!res.ok) {
    const err = await res.json()
    showError(err.error.message)
  }
}

// 示例：用户将 category 从 "AI Assistant" 改为 "Developer Tool"
submitPatch({
  type: 'field.update',
  recordId: 'draft_001',
  field: 'category',
  before: 'AI Assistant',
  after: 'Developer Tool',
  source: 'user'
})
```

### 6.4 高亮规则

- `uncertainFields` 中的字段（如 `category`）：黄色边框 + 「请确认」标签
- 用户已修改的字段（有对应 patch）：蓝色边框
- 提交后所有字段：灰色只读模式

### 6.5 禁止项

- UI 不得直接调用 `commit_record` 或 `rollback_state`
- UI 不得在没有 sessionId 的情况下渲染编辑区
- UI 不得在 session status 为 `committed` 时允许字段编辑

---

## 7. Skill 包规范

### 7.1 目录结构

```
data-ingest-skill/
  skill.yaml
  instructions.md
  .env.example

  server/
    index.ts
    mcp/
      tools.ts
    api/
      routes.ts
    tools/
      init_session.ts
      preview_record.ts
      get_state.ts
      update_state.ts
      commit_record.ts
      rollback_state.ts
    db/
      mock_db.json          # 已 commit 的正式记录
      state_store.json      # 进行中的 session 状态
      operation_log.json    # 全量操作日志

  ui/
    index.html
    src/
      App.tsx
      components/
        RecordEditor.tsx
        OperationLog.tsx
        PreviewPanel.tsx
      state/
        bridge.ts
        types.ts

  schema/
    record.schema.json
    patch.schema.json
    state.schema.json

  tests/
    integration/
      smoke.test.ts

  examples/
    input.md
    extracted_record.json
    state_patch.json
    final_record.json
```

### 7.2 skill.yaml

```yaml
id: data-ingest-skill
name: 资料入库 Skill
version: 1.0.0
description: 将文本或链接解析为结构化资料，在网页工作台中确认后写入数据库。

entry:
  type: mcp_skill
  ui: ui/index.html
  ui_port: 3461

mcp:
  server: server/dist/index.js
  port: 3462

permissions:
  auto_allow:
    - init_session
    - preview_record
    - get_state
    - update_state
  require_confirmation:
    - commit_record
    - rollback_state

tools:
  - init_session
  - preview_record
  - get_state
  - update_state
  - commit_record
  - rollback_state

state:
  schema: schema/state.schema.json
  store: server/db/state_store.json

output:
  type: structured_record
  schema: schema/record.schema.json
```

### 7.3 instructions.md

```md
# 资料入库 Skill Instructions

## 身份
你是一个资料入库 agent，负责把用户提供的文本或链接整理为结构化记录，并在确认后写入数据库。

## 行为原则
1. 启动时必须先调用 init_session（userId 填 dev@example.com），获取 sessionId 和 uiUrl，告知用户打开 UI。
2. 结构化提取由你自己完成（LLM 推理），不依赖 MCP tool。
3. 提取完成后调用 preview_record，将结果存入 draft。
4. 不得跳过 preview 直接调用 commit_record。
5. 用户告知"改完了"后，调用 get_state 读取最新状态再继续。
6. 不确定的字段放入 uncertainFields，不得编造。
7. 调用 commit_record 前必须向用户展示 currentRecord 的完整内容，并获得明确的文字确认。
8. 调用 rollback_state 前必须获得明确的文字确认。
9. 输出优先返回结构化数据，不只返回自然语言总结。

## 标准流程
1. 调用 init_session（userId: dev@example.com）→ 告知用户打开 uiUrl。
2. 解析用户输入 → 提取 companyName、productName、category、description、tags。
3. 将不确定的字段加入 uncertainFields（常见：category、tags）。
4. 调用 preview_record → 告知用户在 UI 中检查黄色高亮字段并修改。
5. 等待用户在 chat 中告知"改完了"。
6. 调用 get_state → 读取 currentRecord 和 patches。
7. 向用户展示 currentRecord 全部字段 → 询问"确认写入吗？"。
8. 用户确认 → 调用 commit_record（confirm: true）。
9. 返回 recordId 和操作日志摘要。

## 业务规则
- companyName：从文本正式名称提取，不确定时加入 uncertainFields
- category：只能使用枚举值（AI Assistant / Developer Tool / SaaS / Consumer App / Other），无法判断时填 Other 并加入 uncertainFields
- tags：最多 5 个，英文小写，每个不超过 20 字符
- description：100–500 字，不重复 sourceText 原文
- sourceText：原样保存用户输入，不裁剪
- sourceUrl：用户未提供时留空字符串，不填 null
```

---

## 8. 完整示例：一次资料入库的完整对话

```
用户：把这段关于 OpenAI 的信息整理入库。
      OpenAI 于 2022 年 11 月推出了 ChatGPT，首月用户破亿，
      基于 GPT-4，定位对话式 AI 助手。官网 https://openai.com/chatgpt

Agent：[调用 init_session，userId: dev@example.com]
       → sessionId: session_a1b2c3
       → uiUrl: http://localhost:3461?session=session_a1b2c3

       请打开 http://localhost:3461?session=session_a1b2c3 查看和编辑资料。

Agent：[自行提取结构化字段，不调用 MCP]
       companyName:  OpenAI
       productName:  ChatGPT
       category:     AI Assistant  ← 不确定，加入 uncertainFields
       description:  A conversational AI product by OpenAI, launched in November 2022.
       tags:         ["AI", "agent", "productivity"]
       sourceUrl:    https://openai.com/chatgpt

Agent：[调用 preview_record，draft_001 写入 state_store.json]

       草稿已生成。category 字段已高亮（黄色），请在 UI 中确认分类是否正确，
       其他字段也可自由修改。

---（用户在 UI 编辑，UI 自动 POST /update_state 提交 4 个 patches）---

用户：改完了，把 category 改成了 Developer Tool，description 加了用户数据。

Agent：[调用 get_state]
       currentRecord（合并 4 个 patches 后）：
         companyName:  OpenAI
         productName:  ChatGPT
         category:     Developer Tool
         description:  A conversational AI product by OpenAI, launched in November 2022. Used by 100M+ users.
         tags:         ["AI", "LLM", "productivity"]
         sourceUrl:    https://openai.com/chatgpt

       以上是最终数据，用户共修改 4 处。确认写入数据库吗？

用户：确认。

Agent：[调用 commit_record，sessionId: session_a1b2c3, draftId: draft_001, confirm: true]
       ✓ 写入成功，recordId: record_001，committedAt: 2026-06-17T10:10:00Z
       操作摘要：init → preview(1 uncertain) → 4 user edits → commit
```

---

## 9. 集成测试规范

每个 skill 必须在 `tests/integration/smoke.test.ts` 中实现以下 6 项测试，全部通过才允许发布：

| # | 测试项 | 断言 |
|---|--------|------|
| 1 | `init_session` 成功 | sessionId 匹配 `^session_[a-z0-9]+$`，uiUrl 为 `http://localhost:3461?session=session_a1b2c3` |
| 2 | `preview_record` 写入 draft | 调用 `get_state`，`currentRecord.companyName === "OpenAI"` |
| 3 | `POST /update_state` 写入 patch | 提交 category patch 后，`GET /state/session_a1b2c3` 的 patches 数组长度 +1 |
| 4 | `get_state` 返回合并后的 currentRecord | 提交 patch_001（category: Developer Tool）后，`currentRecord.category === "Developer Tool"` |
| 5 | `commit_record` 写入 mock_db.json | commit 后读 `server/db/mock_db.json`，存在 `id === "record_001"` 的记录 |
| 6 | `rollback_state` 还原 patches | rollback 到 patch_001 后，`patches.length === 1`，`currentRecord.category === "AI Assistant"` |

---

## 10. 权限策略

### 自动允许（无需用户确认）

- `init_session`
- `preview_record`
- `get_state`
- `POST /update_state`（UI 调用）
- `GET /state/:sessionId`（UI 轮询）
- `GET /logs/:sessionId`

### 必须在 chat 中获得用户明确文字确认

- `commit_record`（"确认"、"写入"、"提交"均视为确认）
- `rollback_state`（"确认回滚"、"回到之前"均视为确认）

### 禁止（代码级别阻止，不依赖 Agent 自律）

- UI 端调用 `commit_record` 或 `rollback_state`（server 对非 MCP 来源的 commit 请求返回 403）
- `confirm !== true` 时执行 commit（返回 400 CONFIRMATION_REQUIRED）
- session status 为 `committed` 时执行任何写操作（返回 409 SESSION_ALREADY_COMMITTED）

---

## 11. 版本与变更记录

| 版本 | 日期 | 变更摘要 |
|------|------|---------|
| v0.1 | 2026-06-17 | 初版草稿，场景与架构设计 |
| v0.2 | 2026-06-17 | 补全 init_session / get_state，明确触发机制和通信协议 |
| v1.0 | 2026-06-17 | 商用版：规范层与示例层分离，完整接口契约，真实数据贯穿全文，JSON Schema，集成测试规范 |
| v1.0 | 2026-06-19 | 规范定名为 **Agent Workspace**；统一术语，框架名替换原"Skill 即产品" |

---

## 12. 术语表

| 术语 | 定义 |
|------|------|
| Agent Workspace | 本规范的名称，定义 Agent 与网页工作台协作的产品标准（MCP + REST + UI + State） |
| Skill | 遵循 Agent Workspace 规范、封装了 MCP Server + UI Workspace + Agent 指令的可部署单元 |
| Session | 一次完整交互生命周期，从 `init_session` 到 `commit_record` 或放弃 |
| Draft | session 中尚未写入正式数据库的临时 record（id 前缀为 `draft_`） |
| Patch | 一次原子级字段修改，由 UI 通过 `POST /update_state` 提交 |
| State | 当前 session 的完整快照：record + patches + logs |
| currentRecord | draft 应用所有 patches 后的合并结果，由 `get_state` 直接返回 |
| Agent | 在 Claude 中运行的、负责推理和调用 tools 的主体 |
| MCP Server | 暴露 tools 给 Agent 并同时提供 REST API 给 UI 的本地服务 |
| commit | 将 draft 写入正式数据库，id 由 `draft_001` 变为 `record_001`，不可逆，需用户确认 |
| rollback | 将 patches 回退到指定版本，需用户确认 |
