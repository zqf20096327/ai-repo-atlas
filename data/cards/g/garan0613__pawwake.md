# garan0613/pawwake

⭐ 183 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/garan0613/pawwake) · 个人维护 · 中文 README

**给任意 LLM 客户端加长期记忆的转发网关**

部署在你与 LLM 服务商之间的轻量代理网关，提供 OpenAI 兼容的 /v1/chat/completions 接口与 /mcp 记忆工具端点。核心机制为三层记忆架构（碎片→事件→核心），后台用小模型从对话提取记忆并在后续请求注入；支持常驻记忆、关键词+向量混合搜索、预置记忆导入，以及通过 A/B 区轮转+摘要压缩利用 prompt caching 降低 token 开销。纯转发模式无需数据库即可运行，记忆功能需外接 PostgreSQL；可在 Render、Railway 等平台一键部署，并配有 Dashboard 管理界面。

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

- 三层记忆架构：碎片→事件→核心，支持手动标记、合并与撤回
- 通过 /mcp 提供九个记忆工具（添加/搜索/更新/软删除/恢复等）
- 分区缓存 A/B 轮转+摘要压缩，利用 prompt caching 节省 token
- 兼容所有 OpenAI 格式客户端与服务商，改 API_BASE_URL 即可切换

## 适用场景

- 给 ChatBox、NextChat 等客户端的 AI 陪伴加上跨会话长期记忆
- 通过固定 session ID 在多个平台间衔接同一条对话线
- 长对话场景下用分区缓存降低 token 费用
- 把希望 AI 预先知道的信息批量导入为预置记忆

## 场景标签

`Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: 一个轻量级转发网关，在你和 LLM 之间加一层记忆系统。支持任何 OpenAI 兼容客户端（Kelivo、ChatBox、NextChat 等）和任何 LLM 服务商（OpenRouter、OpenAI、本地 Ollama 等）。
> L232: |`/v1/chat/completions`|POST|核心转发接口（OpenAI 兼容）|
> L296: 1. **你发消息** → 网关从数据库搜索相关记忆

## 星数曲线

```mermaid
xychart-beta
    title "garan0613/pawwake 星数(近 13 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 170 --> 185
    line [171, 172, 173, 174, 175, 174, 175, 180, 181, 182, 184, 183, 183]
```

2026-11-15 171 → 2026-12-14 183（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `73cac1d0584d` · [字段定义](../../DATASET.md)*
