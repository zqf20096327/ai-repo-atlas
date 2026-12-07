# 114514ggb/ATRI-bot

⭐ 69 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/114514ggb/ATRI-bot) · [官网](https://xn--jlq249bliy.top/) · 个人维护

**深度定制的 QQ 群聊 LLM 机器人，含记忆、工具调用与 Web 面板**

基于 Python 3.14 的 QQ 机器人，通过 OneBot v11 协议端（推荐 LuckyLillia）对接 QQ，以群聊场景为核心。实现完整的 LLM 聊天链路：提示词构建、Function Calling、MCP 工具调用、结构化 JSON 决策解析；含两级记忆（滑动上下文压缩 + pgvector 长期向量记忆）与混合检索（向量 + pgroonga 全文、RRF 融合）。内置 Web 管理面板支持在线聊天与配置编辑，模型接口支持任意 OpenAI 兼容供应商，可多 Key 轮询与备用模型切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 聊天全链路：Function Calling、MCP 工具、18 个内置工具与子 Agent
- 两级记忆系统：短期上下文压缩 + pgvector 长期向量记忆
- 混合检索（向量 + pgroonga 全文）与 RRF 融合 + 时间衰减评分
- Web 管理面板：在线聊天、配置编辑、日志与记忆浏览

## 适用场景

- 在 QQ 群里部署一个可长期记住成员偏好、主动融入话题的聊天 Bot
- 学习从零搭建 LLM Bot 的完整工程实践（提示词、工具调用、RAG、依赖注入）
- 通过 Web 面板在浏览器中与 Bot 对话并管理配置

## 场景标签

`聊天机器人` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L45: 一个基于 **LuckyLillia**（OneBot v11 协议端）对接的 QQ Bot，以群聊场景为核心深度定制
> L34: - **完整的 LLM 聊天全链路**：从提示词构建、Function Calling、MCP 工具调用，到结构化 JSON 决策解析

## 星数曲线

```mermaid
xychart-beta
    title "114514ggb/ATRI-bot 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-12-06", "2026-12-07"]
    y-axis "stars" 65 --> 71
    line [66, 67, 68, 69, 70, 69, 69]
```

2026-11-07 66 → 2026-12-07 69（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5478d50722ae` · [字段定义](../../DATASET.md)*
