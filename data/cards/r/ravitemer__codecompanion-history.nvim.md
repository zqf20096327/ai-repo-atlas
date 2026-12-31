# ravitemer/codecompanion-history.nvim

⭐ 193 · Lua · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ravitemer/codecompanion-history.nvim) · 个人维护

**Neovim 开发者的 codecompanion.nvim 聊天历史保存/浏览/恢复扩展**

为 codecompanion.nvim（v20+）提供历史与会话管理的扩展插件：将 AI 聊天无损持久化为本地 JSON（原子写入），支持 telescope/snacks/fzf-lua/mini.pick 等 5 种选择器浏览、批量删除、重命名、去重，可按项目目录过滤与存储；通过后台 LLM 请求自动生成聊天标题与跨聊天摘要，可选接入 VectorCode 做语义检索与长期记忆；对 ACP 适配器（Codex、Gemini CLI、Claude Code 等）持久化 session_id 以恢复会话。要求 Neovim >= 0.12.0 且已安装 codecompanion.nvim >= 20。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损 v20 持久化：消息、工具输出、适配器/模型、token、cwd 与 ACP session_id
- 5 种选择器带 mtime 校验的 LRU 预览缓存，选择器内完成增删改
- 后台 LLM 自动生成标题与跨聊天摘要，支持多 HTTP 适配器
- 纯 vim.uv 原子文件写入，无需 plenary.nvim

## 适用场景

- 在 Neovim 里保存并按项目检索 AI 编程聊天记录
- 多轮会话关闭后恢复上下文继续对话
- 为历史聊天生成摘要并做语义搜索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: A full-featured history, session management, and long-term memory extension for codecompanion.nvim (`v20+`).
> L24: - **Lossless v20 Persistence:** Atomic `0600` temp+rename writes via `vim.uv`, preserving messages (including PDFs,

## 星数曲线

```mermaid
xychart-beta
    title "ravitemer/codecompanion-history.nvim 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 191 --> 196
    line [195, 194, 193, 192, 193, 193]
```

2026-12-02 195 → 2026-12-31 193（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8553eeebb51f` · [字段定义](../../DATASET.md)*
