# Hamster-Prime/Smart_Group_Bot

⭐ 130 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Hamster-Prime/Smart_Group_Bot) · 个人维护 · 中文 README

**给 Telegram 群主和管理员：用 LLM 做群聊陪伴与群组治理的机器人**

由大模型驱动的 Telegram 群聊机器人，将聊天参与与群组治理合并到同一消息管线。治理功能包括三级内容审核（关键词/正则/LLM 语义）、入群人机验证（Cloudflare Turnstile/hCaptcha）、爆破防护、每日资料巡检与民主投票封禁；聊天功能包括独立决策模型判断是否发言、14 个 function calling 技能（联网搜索、网页抓取等）、分层记忆（500 条热窗口 + 7 天档案，FTS5/BM25 与向量融合召回）、贴纸学习与豆包 TTS。配置通过 Telegram Mini App 可视化完成，密钥加密入库；Docker 或源码部署，需公网 HTTPS 地址。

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

- 六种模型角色（main/decision/moderation/vision/compress/embed）可分别选型并配 fallback 回退链
- 基于 LiteLLM 接入 OpenAI/Anthropic/Gemini 及任意 OpenAI 兼容网关
- 三级内容审核按 0.0–1.0 置信度分级处置（warn/delete/ban）
- 分层记忆：SQLite FTS5/BM25 与向量融合检索 7 天历史消息

## 适用场景

- 管理成员众多的 Telegram 群，自动化入群验证与广告机清理
- 让机器人参与群聊并按需调用联网搜索等技能
- 用自然语言群规配置内容审核并对违规者分级处置

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L11: > 一个由大模型驱动的 Telegram 群聊智能机器人，把「聊天陪伴」和「群组治理」合并进同一条消息管线：既能自然地参与群聊、调用技能查资料，也能完成内容审核、入群验证、爆破防护和民主投票封禁。全部运行配置在 Telegram 
> L33: |🔌 **多供应商大模型**|基于 LiteLLM 接入 OpenAI / Anthropic / Gemini / 任意 OpenAI 兼容网关；main、decision、moderation、vision、compress、

## 星数曲线

```mermaid
xychart-beta
    title "Hamster-Prime/Smart_Group_Bot 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 115 --> 131
    line [116, 117, 118, 119, 120, 119, 120, 128, 129, 130, 130]
```

2026-12-02 116 → 2026-12-31 130（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0a8618de4a3c` · [字段定义](../../DATASET.md)*
