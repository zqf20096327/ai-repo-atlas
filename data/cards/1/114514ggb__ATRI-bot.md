# 114514ggb/ATRI-bot

⭐ 69 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/114514ggb/ATRI-bot) · [官网](https://xn--jlq249bliy.top/) · 个人维护 · 中文 README

**以群聊为核心的 QQ LLM 机器人，带记忆与工具调用**

基于 NapCat（OneBot v11）协议端对接的 QQ 机器人，以群聊场景深度定制。核心是自实现的 LLM 聊天链路：结构化 JSON 决策（回复/更新画像/静默）、Function Calling 与 MCP 工具调用、18 个内置工具，以及两级记忆系统（滑动上下文压缩 + pgvector 长期向量记忆，向量+全文双路召回 RRF 融合）。附带 Web 管理面板、插件系统、Docker 代码沙盒、GPT-SoVITS 语音合成（可选）。仅支持 PostgreSQL 数据库，Python 3.14 环境。作者自述为个人学习性质项目。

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

- 两级记忆系统：短期上下文压缩 + pgvector 长期向量记忆与 RRF 混合检索
- 支持 Function Calling、MCP 协议与 Skills，内置 18 个工具
- Web 管理面板：配置在线编辑、浏览器聊天、多会话与流式输出
- 多供应商 Key 池轮询与主模型异常时自动切换备用模型

## 适用场景

- 给 QQ 群部署一个有长期记忆和用户画像的聊天机器人
- 学习如何从零搭建含 Function Calling 与 RAG 的 LLM Bot 全链路
- 通过 Web 面板在浏览器里管理与 Bot 的多会话对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L45: 一个基于 **NapCat**（OneBot v11 协议端）对接的 QQ Bot，以群聊场景为核心深度定制
> L34: - **完整的 LLM 聊天全链路**：从提示词构建、Function Calling、MCP 工具调用，到结构化 JSON 决策解析
> L49: 完全自主实现的 LLM 聊天全链路，从输入处理到输出决策全部可控：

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cad71a32fd29` · [字段定义](../../DATASET.md)*
