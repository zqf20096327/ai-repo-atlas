# griptape-ai/griptape

⭐ 2,595 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/griptape-ai/griptape) · [官网](https://www.griptape.ai) · 组织维护

**面向开发者的 Python 生成式 AI 应用框架**

Griptape 是一个 Python 框架，用于开发生成式 AI 应用，提供 LLM、RAG 等方面的抽象。核心组件包括 Structures（Agents/Pipelines/Workflows）、Tasks、三类 Memory、可更换 provider 的 Drivers（覆盖提示、嵌入、重排、向量存储、图像生成、语音转录、网页搜索抓取、可观测性）、内置与自定义 Tools，以及 RAG/抽取/摘要/评测等 Engines。通过 Drivers 可在改动少量业务逻辑的情况下切换外部服务与 provider。提供文档、Trade School 免费课程与示例代码，另有配套可视化桌面应用 Griptape Nodes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agents/Pipelines/Workflows 三类 Structures 组织任务
- Drivers 抽象支持更换 LLM 与外部服务 provider
- 内置 RAG、抽取、摘要、评测四类 Engines
- 提供会话/任务/元数据三种 Memory 组件

## 适用场景

- 构建带记忆与工具调用的 AI Agent
- 搭建模块化 RAG 流水线
- 从非结构化文本抽取 JSON/CSV 数据
- 编排并行的多任务 AI 工作流

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Griptape is a Python framework designed to simplify the development of generative AI (genAI) applications.
> L37: They allow you to swap out functionality and providers with minimal changes to your business logic.
> L75: - 📊 **RAG Engine** is an abstraction for implementing modular Retrieval Augmented Generation (RAG) pipelines.

## 星数曲线

```mermaid
xychart-beta
    title "griptape-ai/griptape 星数(近 13 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-11"]
    y-axis "stars" 2585 --> 2596
    line [2586, 2587, 2588, 2590, 2589, 2588, 2589, 2590, 2591, 2593, 2594, 2595, 2595]
```

2026-11-12 2,586 → 2026-12-11 2,595（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `d5db538d39f9` · [字段定义](../../DATASET.md)*
