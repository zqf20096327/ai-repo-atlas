# garan0613/pawwake

⭐ 182 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/garan0613/pawwake) · 个人维护 · 中文 README

**给任意 LLM 客户端加长期记忆的轻量转发网关**

部署在用户与 LLM 服务商之间的代理网关：转发 OpenAI 兼容请求的同时，从对话中自动提取记忆并存入 PostgreSQL，下次对话检索注入。采用碎片→事件→核心三层记忆架构，支持常驻标记、手动合并/撤回、向量混合搜索（可选 Embedding API）与 MCP 记忆工具；另提供 A/B 区轮转加摘要压缩的分区缓存以利用 prompt caching 降低 token 开销。支持 Render/Railway 一键部署，可退回无数据库的纯转发模式。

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

- 三层记忆架构（碎片/事件/核心）与常驻注入机制
- 通过 /mcp 提供九个记忆管理工具
- 分区缓存 A/B 轮转 + 摘要压缩，利用 prompt caching 降低 token 费用
- 兼容所有 OpenAI 格式客户端与 API 服务商

## 适用场景

- 给 Kelivo/ChatBox/NextChat 等客户端接入跨会话长期记忆
- 在 Render/Railway 免费额度上低成本部署个人 AI 网关
- 通过分区缓存节省高频对话的 token 开销
- 跨平台固定 session ID 衔接同一对话线

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: 一个轻量级转发网关，在你和 LLM 之间加一层记忆系统。支持任何 OpenAI 兼容客户端（Kelivo、ChatBox、NextChat 等）和任何 LLM 服务商（OpenRouter、OpenAI、本地 Ollama 等）。
> L232: |`/v1/chat/completions`|POST|核心转发接口（OpenAI 兼容）|
> L283: 只要兼容 OpenAI 聊天格式就行。改 `API_BASE_URL` 环境变量即可切换：

## 星数曲线

```mermaid
xychart-beta
    title "garan0613/pawwake 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 167 --> 183
    line [168, 170, 171, 172, 173, 174, 175, 174, 175, 180, 181, 182, 182]
```

2026-11-08 168 → 2026-12-08 182（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2a577aa7323c` · [字段定义](../../DATASET.md)*
