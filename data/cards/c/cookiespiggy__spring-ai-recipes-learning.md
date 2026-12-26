# cookiespiggy/spring-ai-recipes-learning

⭐ 11 · Java · 推送 2026-07-12 · [GitHub](https://github.com/cookiespiggy/spring-ai-recipes-learning) · 个人维护 · 中文 README

**Spring AI 中文实战教程：24 个模块覆盖 ChatClient 到 A2A**

基于 Spring Boot 4.1 + Spring AI 2.0 + Java 21 的 Gradle 多模块教程项目，将 habuma/spring-ai-recipes 重组为 24 个手写模块，按阶段排列：基础对话、可观测性、工具调用、RAG、安全防护栏、语义缓存、MCP 服务端与客户端、长期记忆、Graph 工作流、A2A、语音聊天。每模块配套中文教程与关键概念速查文档，需自备 OpenAI 或 DashScope 兼容端点的 API Key。附多 Agent 取舍动机讲解与面试问答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个循序渐进模块，覆盖 ChatClient→RAG→MCP→Agent→A2A
- MCP 阶段含 STDIO/HTTP 传输、API-Key 鉴权与服务端采样
- 附 Graph 工作流与多 Agent 取舍的动机讲解与 Q&A
- 兼容 OpenAI 及 DashScope（通义千问）端点

## 适用场景

- Java 工程师系统学习 Spring AI 各项能力
- 搭建带鉴权与采样的 MCP 服务端和客户端
- 了解多 Agent 与 Graph 编排的适用边界

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: > **Spring AI / Spring Boot AI Agent 中文实战教程**。从 ChatClient 基础对话出发，循序渐进覆盖 **RAG（检索增强生成）**、**MCP（Model Context Protoco
> L7: > 📖 跟着 Craig Walls 的 Spring AI Recipes 官方正本，参考并重组为渐进学习路线。
> L102: > 目录编号（`01-`…`24-`）按创建顺序；**学习顺序请遵循下方「阶段」分组与每表左侧的 `#` 列**。

## 星数曲线

```mermaid
xychart-beta
    title "cookiespiggy/spring-ai-recipes-learning 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `58a743a9f90c` · [字段定义](../../DATASET.md)*
