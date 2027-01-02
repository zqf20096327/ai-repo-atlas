# Code2qing/Chimey

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Code2qing/Chimey) · 个人维护

**有长期记忆、懂群气氛的 Telegram AI 群友机器人**

面向 Telegram 群组与超级群的 AI 群友机器人：成员可 @bot、/ask 或回复消息做带引用链接的问答，可发送图片做多模态问答并获取语音回复；管理员在群内切换预设人设与绑定音色，维护群共享记忆。针对经典 RAG 在群聊场景的缺陷提供工程化处理：运行时时钟注入做相对时间查询、SQL 聚合做事件计数、规则分块降低嵌入成本、递归 CTE 追溯回复链、消息深链做事实溯源。部署依赖 PostgreSQL 18（含 pgvector/pg_textsearch/pg_bigm 扩展）与 Redis 7.2+。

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

- 群史长期记忆：向量+BM25 检索、消息深链引用、别名池归因
- 群聊工程化机制：运行时时钟注入、SQL 聚合校验、递归 CTE 回复链
- 超级管理员 Telegram 私聊控制台，零重启管理 LLM 提供商/记忆/TTS/主动发言
- 双语交互安装器 deploy.sh，支持 Docker Compose 或本地 uv 源码运行

## 适用场景

- 让 AI 机器人以可配置人设参与群聊并回答群史问题
- 检索和统计多年 Telegram 群消息记录
- 为多个群组集中管理机器人人设、音色与配额

## 场景标签

`聊天机器人` `RAG` `Agent 记忆` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A Telegram AI groupmate with long-term memory and social awareness — customizable personas & expressive voices, ye
> L17: **Chimey** is an AI groupmate built specifically for Telegram groups and supergroups, engineered to solve the class
> L21: - Super Admins manage everything live in a **full Telegram inline DM console** — LLM providers & pricing, vector/BM

## 星数曲线

```mermaid
xychart-beta
    title "Code2qing/Chimey 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-12-19 18 → 2027-01-02 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b99045e87d34` · [字段定义](../../DATASET.md)*
