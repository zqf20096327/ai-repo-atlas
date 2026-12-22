# Chameleon-Labs-LLC/ChatMaster

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Chameleon-Labs-LLC/ChatMaster) · 组织维护

**给 Discord 服务器提供 BBS 功能、私有频道与多 LLM 聊天的机器人**

基于 discord.py 与 aiosqlite 的 Discord 机器人，功能覆盖三类：复古 BBS 功能（帖子、看板绑定、订阅、排行榜、搜索）、私有频道管理（自动建频道、所有权转移、访问角色控制、key 限制）、以及 LLM 聊天机器人。LLM 部分通过 LiteLLM 接入多家模型，支持多 AI 人格（personality）管理与多 LLM 频道中多模型轮流对话，附带记忆存储、聊天统计、历史导出与 GDPR 数据导出/删除命令。需 Python 3.10+ 与 Discord Developer Portal 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 LiteLLM 接入 OpenAI、Anthropic、Gemini 模型
- 多 AI 人格管理与多 LLM 频道多模型对话（/multi_llm）
- 私有频道自动创建、所有权转移与 key 权限管理
- BBS 看板、订阅、排行榜与 GitHub 仓库索引命令

## 适用场景

- 在 Discord 服务器里给成员提供带人格设置的 AI 聊天
- 为服务器成员自动分配一对一私有频道
- 在频道内做 BBS 式发帖、订阅与排行互动

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: A Discord bot that combines retro BBS features, private channel management, and an AI chatbot with multiple personal
> L12: - For the chatbot, configure `llm` in `config.yaml` (model + API key). Supported via [litellm]: OpenAI (e.g. `gpt-5

## 星数曲线

```mermaid
xychart-beta
    title "Chameleon-Labs-LLC/ChatMaster 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6dbba546049d` · [字段定义](../../DATASET.md)*
