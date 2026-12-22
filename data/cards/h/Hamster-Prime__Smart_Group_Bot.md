# Hamster-Prime/Smart_Group_Bot

⭐ 129 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Hamster-Prime/Smart_Group_Bot) · 个人维护 · 中文 README

**Telegram 群聊的 LLM 管理机器人：聊天、审核、治理一体**

基于 aiogram 与 LiteLLM 的 Telegram 群聊机器人，将对话陪伴与群组治理合并到同一条消息管线。核心机制：独立决策模型判断是否回复；通过 LiteLLM 接入多家供应商并支持六种模型角色（main/decision/moderation/vision/compress/embed）与 fallback 回退链；内容审核按关键词/正则/LLM 语义三种规则分级处置；分层记忆用 SQLite FTS5/BM25 与向量召回检索历史消息。配置通过 Telegram Mini App 可视化完成，推荐 Docker 部署，需公网 HTTPS 地址供 Mini App 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种模型角色分别选型，支持 fallback 链自动降级
- 三级内容审核：关键词、正则、LLM 语义，按置信度分级处置
- 分层记忆：500 条热窗口 + 7 天档案，FTS5/BM25 与向量融合召回
- 全部配置在 Telegram Mini App 内可视化完成，密钥加密入库

## 适用场景

- 给 Telegram 群接入一个能聊天、查资料的 LLM 机器人
- 自动审核群内广告与违规内容并分级处置
- 入群人机验证与爆破防护等群组安全治理
- 利用历史消息记忆让机器人延续群聊上下文

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L11: > 一个由大模型驱动的 Telegram 群聊智能机器人，把「聊天陪伴」和「群组治理」合并进同一条消息管线：既能自然地参与群聊、调用技能查资料，也能完成内容审核、入群验证、爆破防护和民主投票封禁。全部运行配置在 Telegram 
> L33: |🔌 **多供应商大模型**|基于 LiteLLM 接入 OpenAI / Anthropic / Gemini / 任意 OpenAI 兼容网关；main、decision、moderation、vision、compress、
> L321: - **分层记忆**：上下文只维护每群最近 500 条；更早原文进入 7 天档案，通过 FTS5/BM25 + 向量融合按当前问题渐进召回

## 星数曲线

```mermaid
xychart-beta
    title "Hamster-Prime/Smart_Group_Bot 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 114 --> 130
    line [115, 116, 117, 118, 119, 120, 119, 120, 128, 129, 129]
```

2026-11-23 115 → 2026-12-22 129（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e1e2545293f3` · [字段定义](../../DATASET.md)*
