# kldhsh123/Afterglow

⭐ 333 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/kldhsh123/Afterglow) · [官网](https://afterglow.kldhsh.top) · 个人维护 · 中文 README

**从真实聊天记录构建关系记忆的本地 AI 陪伴工具**

本地部署的 AI 陪伴应用：将导出的真实聊天记录清洗、切分并向量化（LanceDB 本地存储），结合角色设定、作息模式、生活状态与关系记忆，通过 RAG 五路向量检索为聊天模型提供历史证据，生成延续原有交流风格的回复；提供 OpenAI 兼容 API 供外部客户端接入。不做模型微调、不修改权重。支持 QQ/微信/抖音/WhatsApp/Telegram/Discord 等多种导出格式导入，提供 Windows 桌面客户端、Docker 部署与源码运行三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层文本历史、图像描述与 Live 记忆的五路向量混合检索（RRF，可选重写/rerank）
- 支持 QQChatExporter、WeFlow、抖音、WhatsApp、Telegram、DiscordChatExporter 多源导入
- 本地优先存储：LanceDB 向量、角色与资源缓存，含 PII 脱敏与 Bearer 认证
- OpenAI 兼容 Chat Completions/Responses API，配套 QQ/微信 bot 适配器

## 适用场景

- 将多年聊天记录转化为 AI 陪伴对话的记忆来源
- 为 QQ/微信搭建延续个人表达风格的聊天 bot
- 离线分析聊天记录的时间线、性格与关系报告

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L38: Afterglow is a locally hosted AI companion. It cleans, splits and vectorizes real chats, then combines persona, cir
> L52: |Open integration|OpenAI-compatible Chat Completions and Responses APIs for external clients|
> L84: Afterglow Desktop is the Windows desktop client for Afterglow. It bundles the original Afterglow core and a portabl

## 星数曲线

```mermaid
xychart-beta
    title "kldhsh123/Afterglow 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-17", "2026-12-20", "2026-12-23"]
    y-axis "stars" 326 --> 334
    line [327, 328, 327, 329, 331, 332, 333, 333]
```

2026-11-24 327 → 2026-12-23 333（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `798f7c504771` · [字段定义](../../DATASET.md)*
