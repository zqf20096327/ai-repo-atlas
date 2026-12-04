# garan0613/pawwake

⭐ 175 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/garan0613/pawwake) · 个人维护 · 中文 README

**给任意 LLM 客户端加长期记忆的转发网关**

部署在客户端与 LLM 服务商之间的轻量转发网关：转发 OpenAI 兼容请求的同时，自动从对话提取关键信息存入 PostgreSQL，下次对话检索注入相关记忆。提供碎片/事件/核心三层记忆架构、常驻标记、MCP 记忆工具（八个工具）、A/B 区轮转的分区缓存以利用 prompt caching 省 token、对话线管理与 Dashboard 热更新配置。可先以无数据库的纯转发模式运行，加 PostgreSQL 后开启记忆功能；支持 Render/Railway 一键部署。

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

- 碎片→事件→核心三层记忆架构，支持常驻记忆绕过检索阈值注入
- 通过 /mcp 向前端提供八个记忆管理工具（增删改查/软删除/常驻）
- 分区缓存（A/B 区轮转+摘要压缩）利用 prompt caching 降低 token 开销
- 兼容所有 OpenAI 格式客户端与 API 服务商，切换仅需改 API_BASE_URL

## 适用场景

- 让 ChatBox/Kelivo 等客户端聊天时记住长期偏好与背景信息
- 多平台聊天通过固定 session ID 衔接同一条对话线
- 通过分区缓存降低高频长对话的 token 费用
- 在 Render/Railway 免费额度内零成本部署个人 AI 网关

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: 一个轻量级转发网关，在你和 LLM 之间加一层记忆系统。支持任何 OpenAI 兼容客户端（Kelivo、ChatBox、NextChat 等）和任何 LLM 服务商（OpenRouter、OpenAI、本地 Ollama 等）。
> L17: Give your AI long-term memory. A lightweight proxy gateway that adds a memory layer between you and any LLM.
> L232: |`/v1/chat/completions`|POST|核心转发接口（OpenAI 兼容）|

## 星数曲线

```mermaid
xychart-beta
    title "garan0613/pawwake 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 161 --> 176
    line [164, 162, 168, 170, 171, 172, 173, 174, 175, 174, 175, 175]
```

2026-11-01 164 → 2026-12-04 175（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `35525942a74f` · [字段定义](../../DATASET.md)*
