# VS Code Core vs Copilot Chat 插件 — 职责划分

核心原则：**VS Code 提供"平台框架 + UI Shell"，Copilot Chat 插件提供"AI 智能 + 业务逻辑"。**

---

## VS Code Core 负责

### 1. Chat UI 框架
- Chat Widget 渲染/布局：`chatWidget`、`chatListRenderer`、`chatInputPart`
- Content Part 组件：thinking block、code block、tool invocation、todo list、question carousel、subagent、diff 等消息的**视觉呈现**
- Chat View Pane、Chat Editor、Agent Sessions 视图

### 2. Chat Editing Service
- 文件修改追踪、diff 展示、checkpoint、accept/reject
- Modified/deleted file entry、notebook editing entry、editor overlay

### 3. Tool 框架 + 少量内置工具
- `languageModelToolsService`：工具注册/发现/调用/确认**框架**
- 内置工具：`editFileTool`、`manageTodoListTool`、`runSubagentTool`、`confirmationTool`
- **Terminal 工具全在 core**：`runInTerminalTool`、`awaitTerminalTool`、`getTerminalOutputTool`、`killTerminalTool` 等（因终端是 core 模块）

### 4. Language Model API 框架
- `languageModels.ts`：模型注册/发现/调度**接口层**，不含具体 AI 调用

### 5. MCP 协议层
- MCP server 连接/注册/配置/sampling 等协议实现、MCP Gateway

### 6. Prompt Files / Hooks 框架
- prompt file parser/validator/hover、`.github/copilot-instructions.md` 解析
- Hooks schema 解析和执行框架

### 7. Inline Chat 框架
- Controller、widget、affordance、overlay、gutter — UI 和操作框架

### 8. Chat Participant API / Chat Sessions 接口

### 9. Chat Setup / Entitlement 检查

---

## Copilot Chat 插件负责

### 1. AI 模型通信（核心）
- 所有 endpoint 调用：`chatEndpoint`、`messagesApi`、`responsesApi`、`copilotChatEndpoint`
- 各种 CAPI proxy 模型、auto mode 切换（`automodeService`）
- BYOK provider：Anthropic、Gemini、OpenAI、Azure、Ollama、xAI、OpenRouter

### 2. GitHub 认证 & Token
- `copilotTokenManager`、GitHub 认证流程

### 3. Chat Participants 注册 & 请求处理
- 注册所有 participant：default/editing/vscode/terminal agent 等
- 请求处理流程：handler → intent 识别 → prompt 构建 → 模型调用 → 响应处理

### 4. Intent 系统
- 各种 intent：agent、editCode、fix、explain、generate、test、search、new 等
- **Tool Calling Loop**：`toolCallingLoop.ts` — agent 模式核心循环

### 5. Prompt 构建
- 所有 system prompt 模板：针对 Anthropic/Gemini/OpenAI/xAI 等
- Prompt 分类器、custom instructions、对话历史摘要

### 6. 绝大多数 Tool 实现
- 文件：`readFile`、`createFile`、`replaceString`、`listDir`、`findFiles`、`findTextInFiles`
- 代码分析：`codebase`、`usages`、`searchWorkspaceSymbols`、`getErrors`
- 其他：`githubRepo`、`vscodeAPI`、`memory`、`askQuestions`、`simpleBrowser`、notebook 工具

### 7. Agent 子系统
- Claude Agent（SDK 集成、session parser、slash commands）
- Copilot CLI（终端集成、session 管理）
- Plan Agent、org/enterprise agent

### 8. Completions / NES / Xtab
- `completions-core/`：ghost text、inline completions 智能逻辑
- `inlineEdits/`：NES 核心（next edit provider、speculative requests）
- `xtab/`：跨 tab 编辑预测

### 9. 上下文收集
- Workspace chunk/semantic search、TypeScript context（server plugin）、Git/SCM context

### 10. 其他业务
- Memory、Trajectory、Chat Replay、Code Review、Telemetry、Experimentation

---

## 速查表

| 维度 | VS Code Core | Copilot Chat 插件 |
|------|-------------|-------------------|
| 角色 | 平台 + UI + API 框架 | AI 智能 + 业务逻辑 |
| UI 渲染 | Chat widget、content parts | 几乎不做（用 VS Code API） |
| 模型调用 | 只定义接口 | 实际调 GitHub/OpenAI/Anthropic API |
| 工具 | 框架 + 内置少量（edit file、terminal 类） | 绝大多数工具实现 |
| Prompt | 无 | 全部 system prompt |
| MCP | 协议层 | endpoint 选择和调用 |
| 代码编辑 | diff 展示、accept/reject UI | 决定编辑什么 |
| 认证 | 通用认证框架 | Copilot token + GitHub 认证 |
| Inline Chat | UI controller + widget | intent + prompt 生成 |
| Completions | API 框架 | ghost text 逻辑 + NES |

**类比**：VS Code core 是"浏览器"（DOM + 事件），Copilot Chat 是"网站应用"（内容 + 后端通信）。
