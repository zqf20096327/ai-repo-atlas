# garan0613/pawwake

⭐ 185 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/garan0613/pawwake) · 个人维护 · 中文 README

**给任意 LLM 客户端加长期记忆的轻量转发网关**

位于用户客户端与 LLM 服务商之间的转发代理，通过改写 API 地址即可接入任何 OpenAI 兼容客户端与服务商。核心机制：自动从对话中提取关键信息存入 PostgreSQL，下次对话检索注入；提供碎片/事件/核心三层记忆架构与常驻标记、MCP 记忆工具（九个工具）、A/B 区轮转的分区缓存以利用 prompt caching 节省 token、跨平台固定 session 的对话线管理、Dashboard 热更新配置。支持纯转发模式（无数据库）起步，可部署在 Render/Railway 免费额度。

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

- 三层记忆架构（碎片→事件→核心）与常驻标记注入
- 通过 /mcp 向兼容前端提供九个记忆管理工具
- 分区缓存 A/B 区轮转 + 摘要压缩利用 prompt caching 降低 token 费用
- 兼容所有 OpenAI 格式客户端与 API 服务商，改环境变量即可切换

## 适用场景

- 让 ChatBox/Kelivo 等聊天客户端的 AI 记住跨会话的个人信息
- 通过固定 session 在多个客户端间延续同一段对话
- 长对话场景下用分区缓存降低 API token 开销

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: 一个轻量级转发网关，在你和 LLM 之间加一层记忆系统。支持任何 OpenAI 兼容客户端（Kelivo、ChatBox、NextChat 等）和任何 LLM 服务商（OpenRouter、OpenAI、本地 Ollama 等）。
> L283: 只要兼容 OpenAI 聊天格式就行。改 `API_BASE_URL` 环境变量即可切换：
> L296: 1. **你发消息** → 网关从数据库搜索相关记忆

## 星数曲线

```mermaid
xychart-beta
    title "garan0613/pawwake 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-22", "2026-12-30"]
    y-axis "stars" 173 --> 186
    line [174, 175, 180, 181, 182, 184, 183, 184, 185, 185]
```

2026-12-01 174 → 2026-12-30 185（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e7b53602e522` · [字段定义](../../DATASET.md)*
