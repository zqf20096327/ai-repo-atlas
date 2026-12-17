# garan0613/pawwake

⭐ 183 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/garan0613/pawwake) · 个人维护 · 中文 README

**给任意 LLM 加长期记忆的轻量转发网关**

部署在用户客户端与 LLM 服务商之间的代理网关：兼容 OpenAI 聊天格式的客户端（Kelivo、ChatBox、NextChat）与服务商，提供三层记忆架构（碎片→事件→核心）、自动记忆提取与注入、MCP 记忆工具、分区缓存以利用 prompt caching 降低 token 开销、对话线管理与 token 统计。记忆功能需 PostgreSQL 数据库，可部署到 Render、Railway 等平台，也提供 Dockerfile；无数据库时可退回纯转发模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层记忆架构（碎片/事件/核心）+ 常驻标记，支持手动合并与撤回
- 通过 /mcp 提供九个记忆工具（增删改查、来源查看、常驻等）
- 分区缓存 A/B 区轮转 + 摘要压缩，利用 prompt caching 省 token
- 兼容所有 OpenAI 格式客户端与服务商，改 API_BASE_URL 即可切换

## 适用场景

- 给没有长期记忆的聊天客户端补上跨会话记忆
- 接 OpenRouter/OpenAI/本地 Ollama 等服务商并统计 token 消耗
- 长对话场景下用分区缓存降低 prompt caching 成本
- 通过 MCP 前端让 AI 直接管理自己的记忆库

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: 一个轻量级转发网关，在你和 LLM 之间加一层记忆系统。支持任何 OpenAI 兼容客户端（Kelivo、ChatBox、NextChat 等）和任何 LLM 服务商（OpenRouter、OpenAI、本地 Ollama 等）。
> L17: Give your AI long-term memory. A lightweight proxy gateway that adds a memory layer between you and any LLM.
> L232: |`/v1/chat/completions`|POST|核心转发接口（OpenAI 兼容）|

## 星数曲线

```mermaid
xychart-beta
    title "garan0613/pawwake 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 170 --> 185
    line [171, 172, 173, 174, 175, 174, 175, 180, 181, 182, 184, 183, 183]
```

2026-11-18 171 → 2026-12-17 183（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `9c6222af03c1` · [字段定义](../../DATASET.md)*
