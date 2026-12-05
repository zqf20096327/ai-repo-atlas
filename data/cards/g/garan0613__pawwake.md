# garan0613/pawwake

⭐ 180 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/garan0613/pawwake) · 个人维护 · 中文 README

**给任意 LLM 客户端加长期记忆的转发网关**

在客户端与 LLM 服务商之间部署的 OpenAI 兼容转发网关：对话时检索并注入相关记忆，回复后用小模型在后台提取关键信息存入 PostgreSQL。提供碎片/事件/核心三层记忆架构、常驻标记、关键词+向量混合搜索、九个 MCP 记忆工具，以及通过 A/B 区轮转+摘要压缩利用 prompt caching 降低 token 开销的分区缓存。支持 Render/Railway 一键部署，可退回纯转发模式，可部署在免费额度内。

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

- 三层记忆架构（碎片→事件→核心），支持手动合并、撤回与来源查看
- 九个 MCP 记忆工具（/mcp），支持软删除与恢复
- 分区缓存 A/B 区轮转+摘要压缩，正常轮次 90% token 走缓存读取（0.1x 价格）
- 兼容任何 OpenAI 格式客户端与 API 服务商，Dashboard 热更新配置

## 适用场景

- 给 Kelivo/ChatBox/NextChat 等客户端的 AI 聊天加跨会话长期记忆
- 通过分区缓存压缩上下文，节省 token 费用
- 用固定 session ID 在多平台衔接同一条对话线
- 批量导入预置记忆，让 AI 一开始就知道特定信息

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: 一个轻量级转发网关，在你和 LLM 之间加一层记忆系统。支持任何 OpenAI 兼容客户端（Kelivo、ChatBox、NextChat 等）和任何 LLM 服务商（OpenRouter、OpenAI、本地 Ollama 等）。
> L17: Give your AI long-term memory. A lightweight proxy gateway that adds a memory layer between you and any LLM.
> L232: |`/v1/chat/completions`|POST|核心转发接口（OpenAI 兼容）|

## 星数曲线

```mermaid
xychart-beta
    title "garan0613/pawwake 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 161 --> 181
    line [164, 162, 168, 170, 171, 172, 173, 174, 175, 174, 175, 180]
```

2026-11-02 164 → 2026-12-05 180（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1afb120d6f15` · [字段定义](../../DATASET.md)*
