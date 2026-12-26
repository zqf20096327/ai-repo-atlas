# Code2qing/Chimey

⭐ 20 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Code2qing/Chimey) · 个人维护 · 中文 README

**给 Telegram 群组一个有记忆、可插人设的 AI 群友机器人**

面向 Telegram 群组与超级群的自托管 AI 群友机器人：记录群历史并支持按时间/事件检索回答，消息引用转深度链接，看图问答，TTS 语音回复，按活跃度决定是否插话。管理员可在群内 /persona 切换人设；超级管理员通过 Telegram DM 内联控制台配置 LLM 供应商、检索、TTS、限额等，无需重启。部署用 deploy.sh 交互脚本（Docker Compose 或本地 uv 源码），本地运行需 PostgreSQL 17+（含 pgvector/pg_textsearch/pg_bigm 扩展）与 Redis 7.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群历史长期记忆：相对时间查询、事件计数、递归回复链、消息深度链接等工程化处理
- 群内 /persona 切换人设并绑定音色，TTS 语音回复与多模态图片问答
- Telegram DM 内联超级管理控制台，双语界面，配置免重启
- 内置 MCP Server 与 OAuth 2.1，向 Claude/Cursor/Gemini CLI 等 MCP 客户端暴露 5 个只读群记忆工具

## 适用场景

- 让 AI 机器人以可定制人设参与 Telegram 群聊并回答群史问题
- 导入 Telegram Desktop 导出的多年群聊记录建立可检索记忆
- 自托管一个支持多模型、多机器人、按群精细管控的 Telegram AI 助手

## 场景标签

`聊天机器人` `Agent 记忆` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Chimey** is an AI groupmate built specifically for Telegram groups and supergroups, engineered to solve the class
> L154:  - **🌐 Models & Providers**: Tap **➕ Add Provider** (presets for OpenAI, Anthropic, Google Gemini, DeepSeek, OpenR
> L180: - **🔌 Built-in MCP Server & OAuth 2.1**: Exposes 5 read-only group memory tools (`list_chats`, `search_chat_histor

## 星数曲线

```mermaid
xychart-beta
    title "Code2qing/Chimey 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-19 18 → 2026-12-26 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fd2dbcfa582e` · [字段定义](../../DATASET.md)*
