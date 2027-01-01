# Hohlas/ChatSum

⭐ 14 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Hohlas/ChatSum) · 个人维护

**Telegram 机器人：聊天摘要与带引用的归档 RAG 问答**

基于 Telethon 读取账号与 aiogram UI 的 Telegram 服务：将聊天消息汇总为带原始消息链接的主题摘要，并支持对已索引聊天归档的问答，回答必须带可校验的 [S#] 引用（由数据库构建，而非模型文本），无有效引用即拒绝回答。RAG 采用无 agent 框架的确定性管线：本地 multilingual-e5-small 嵌入经 ONNX Runtime 在 CPU 离线推理，FTS5 + 向量检索 + RRF 融合；摘要由外部 LLM 提供商经 OpenAI 兼容层调用。用户配额按消息数计费，可用 Telegram Stars 充值。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 回答强制带 [S#] 引用，引用链接由数据库构建并做语法/范围校验
- 本地嵌入 ONNX Runtime CPU 推理，FTS5+向量+RRF 混合检索
- 支持 Telethon 读取账号池、Guest Mode、定时任务与密钥轮转
- 内置 RAG 基准测试与验证工具链（rag_verify/rag_eval）

## 适用场景

- 为 Telegram 群组生成按主题组织的聊天摘要
- 向聊天归档提问并获得带原始消息出处的回答
- 对群消息按发送者过滤并定时推送摘要报告

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Telegram-бот @ChatSummariBot для структурирования чатов и ответов по их архиву. Сервис собирает сообщения через акка
> L26: - **RAG по архиву:** детерминированный пайплайн без агентного фреймворка — чанкинг с токенизатором модели, локальны

## 星数曲线

```mermaid
xychart-beta
    title "Hohlas/ChatSum 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-26 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7fbcff0d177e` · [字段定义](../../DATASET.md)*
