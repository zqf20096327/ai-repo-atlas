# DemonDamon/AgenticX

⭐ 1,445 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/DemonDamon/AgenticX) · [官网](https://www.agxbuilder.com/) · 组织维护 · 中文 README

**面向开发者的统一多 Agent 平台：SDK、CLI、桌面工作区与企业网关**

提供覆盖三层产品形态的 Agent 技术栈：Python SDK 与 agx CLI 构成核心运行时（编排、工具、MCP、记忆、知识库、Skills、沙箱、可观测性与评估）；Near Desktop 为 Electron 本地优先多 Agent 工作区，默认连接本地 agx serve；Enterprise 版提供门户、管理台与 Go AI Gateway（认证、策略、配额、审计）。支持 Meta-Agent 调度、15+ 模型提供方、A2A 协议、技能自演化与长期自主编码编排。核心包声明 32 个直接依赖，重依赖（torch、pandas 等）为可选 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python SDK + agx CLI + Near Desktop + Enterprise 三形态共享能力核心
- 15+ LLM 提供方接入，含响应缓存与 failover 路由
- MCP Hub 多服务器聚合与沙箱内 MCP 网关
- 分层记忆系统与 GraphRAG 知识库、多脑检索架构

## 适用场景

- 用 Python SDK 构建多 Agent 协作与工具调用应用
- 在本地桌面工作区管理多 Agent 会话与知识库
- 企业内部署带认证、配额与审计的模型网关
- 运行长期自主编码任务的编排与状态管理

## 场景标签

`Agent 框架` `多智能体` `模型网关` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L20: **AgenticX** provides a unified, scalable, production-ready agent technology stack. Developers can build directly w
> L26: - **AgenticX Core / Runtime**: Python SDK, Studio Server, and Agent Runtime for orchestration, tools, MCP, memory, 
> L43: - **LLM Providers**: 15+ providers — OpenAI, Anthropic, Ollama, Gemini, Kimi/Moonshot, MiniMax, Ark/VolcEngine, Zhi

## 星数曲线

```mermaid
xychart-beta
    title "DemonDamon/AgenticX 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1151 --> 1471
    line [1177, 1211, 1226, 1244, 1258, 1276, 1293, 1318, 1338, 1340, 1341, 1342, 1343, 1369, 1373, 1374, 1382, 1390, 1374, 1380, 1392, 1401, 1391, 1397, 1413, 1430, 1445]
```

2026-11-25 1,177 → 2026-12-24 1,445（+268）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b18c2219bb2e` · [字段定义](../../DATASET.md)*
