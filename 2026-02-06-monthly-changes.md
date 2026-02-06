# GitHub Copilot 近一个月主要变化 (2026.01.06 - 2026.02.06)

涉及仓库：`vscode-copilot-chat`、`vscode`

---

## 1. Hooks 扩展点系统（新）

在工具调用前后、会话开始/停止等关键时机注入自定义逻辑。

- **copilot-chat**: `preToolUse` hook、session start/stop hook、subagent hooks
- **vscode core**: `hookActions.ts`、`hookSchema.ts`、`hooksExecutionService.ts`，支持 hook 定义/解析/执行/诊断，兼容 `claude.md` 格式

## 2. Background Agent Sessions（大量迭代）

- 新增 `FolderRepositoryManager`、`ChatSessionWorkspaceFolderService`，支持多仓库/worktree
- 安全：文件夹信任检查、不签名 commits、禁用默认 MCP
- UX：仓库选择器锁定、文件夹预选、badge 显示仓库名、编辑跨 reload 持久化
- **core**: agent session projection 重构至 `experiments/`，新增 titlebar status widget、unified quick access、hover widget

## 3. Claude Agent 深化

- Session Parser 提取为独立模块（`sessionParser/`）
- 新增 `/agents`、`/hooks`、`/memory`、`/terminal` 四个斜杠命令
- 新增 `claudeSettingsChangeTracker`；放开所有 Claude 模型版本；展示工具输出

## 4. Copilot CLI 终端集成（新）

- 终端菜单入口 + `/terminal` 斜杠命令（用 Copilot endpoints 启动 Claude CLI）
- 支持编辑器选区作为 CLI 附件；新增 `userInputHelpers`

## 5. Memory 服务（新）

- 新增 `agentMemoryService.ts`，对接 GitHub 后端 Memory API
- 移除旧 `UserPreferencesTool`，用 Memory 服务替代
- 新增 `repoMemoryContextPrompt.tsx` 注入仓库记忆上下文

## 6. NES (Next Edit Suggestions) 改进

- **Speculative Requests**: 预测性请求，提前获取编辑建议
- **Patch-based 格式 v01**: 基于 patch 的响应格式
- **Adaptive Aggressiveness**: 可配置的自适应激进程度算法
- 重构为 async generator streaming；新增 `nesFeedbackSubmitter`、`expectedEditCaptureController`

## 7. Chat 请求排队 & Question Carousel

- **core**: `chatQueueActions`、`chatQueuePickerActionItem`，实现请求排队
- 联动 `yieldrequested` for steering messages
- 全新 `chatQuestionCarouselPart`（问题轮播 UI）

## 8. Prompt & Agent 定制

- 新增 `promptCategorizer` + `promptCategorizationTaxonomy`（自动 prompt 分类）
- 新增 `agentCustomizationSkillProvider`、`planAgentProvider`
- 拆分 org agent → `githubOrgChatResourcesService` + `githubOrgCustomAgentProvider` + `githubOrgInstructionsProvider`
- **core**: Skills 可注册为斜杠命令

## 9. Trajectory 捕获与导出（新）

- 新增 `trajectory/` 模块：logger、types、adapter、export commands
- 支持 Harbor/ATIF trajectory 捕获

## 10. Chat Replay 笔记本（新）

- `chatReplayNotebookSerializer`：聊天会话序列化为 Notebook 格式

## 11. 其他

| 领域 | 变化 |
|------|------|
| Power 管理 | 新增 `powerService`，chat 请求期间阻止休眠 |
| Inline Chat | 新增 affordance、overlay widget、gutter affordance |
| @workspace | 移除 `@workspace` chat participant |
| MCP Gateway | core 新增 MCP Gateway 服务 |
| Review Agent | `doReview` / `githubReviewAgent` 大量重构 |
| Messages API | Response API / Messages API 更新 |

---

**总体方向**: 从"对话工具"向"自主 Agent 平台"演进——Hooks 扩展点、后台 Sessions、Claude 深度集成、CLI 终端入口、Memory 服务、NES 预测请求、请求排队。
