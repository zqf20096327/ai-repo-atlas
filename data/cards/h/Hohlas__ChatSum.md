# Hohlas/ChatSum

⭐ 14 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Hohlas/ChatSum) · 个人维护

**Telegram 聊天摘要机器人：生成主题摘要并对存档做带引用的 RAG 问答**

基于 @ChatSummariBot 的 Telegram 服务：通过 Telethon 阅读账号收集聊天消息，调用 LLM 按主题生成分块摘要并附原文消息链接，结果可发布到私信、原聊天或分发报告；另对已索引的聊天存档提供 RAG 问答，回答必须带可验证的 [S#] 引用，引用由数据库构建而非模型文本。RAG 管线为确定性流程：模型分词器分块、本地 intfloat/multilingual-e5-small 嵌入（ONNX Runtime CPU 推理）、FTS5+向量检索+RRF 融合。含配额计费（Telegram Stars）、密钥轮换、备份恢复与 rag_verify 评测工具。MIT 许可，Python 3.14，需 SQLite FTS5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ONNX 嵌入推理，RAG 检索阶段无需网络
- FTS5+向量+RRF(k=60) 混合检索与引用校验器
- 回答引用 [S#] 从数据库构建而非模型输出
- 附 rag_verify 合成基准评测管线与指标报告

## 适用场景

- 自动生成 Telegram 群聊的主题摘要与定期速报
- 对聊天存档提问并获取带原文引用的回答
- 管理多个聊天的订阅、配额与分发计划

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Telegram-бот @ChatSummariBot для сжатых обзоров
> L54: - **RAG по архиву:** детерминированный пайплайн без агентного фреймворка —

## 星数曲线

```mermaid
xychart-beta
    title "Hohlas/ChatSum 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-26 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1587986cfb87` · [字段定义](../../DATASET.md)*
