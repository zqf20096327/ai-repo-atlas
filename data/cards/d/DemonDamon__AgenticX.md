# DemonDamon/AgenticX

⭐ 1,369 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/DemonDamon/AgenticX) · [官网](https://www.agxbuilder.com/) · 组织维护 · 中文 README

**面向开发者的多智能体技术栈：SDK、CLI 与桌面工作台**

提供覆盖 Python Agent Runtime、Near Desktop 桌面应用与 Enterprise 版的统一智能体技术栈。核心包含基于 12-Factor Agents 的执行引擎、Meta-Agent 编排、图式工作流、工具系统与 MCP Hub、分层记忆、知识库（GraphRAG）、技能自演化、沙箱与安全层、监控评测框架。开发者可经 pip 安装核心包或使用 agx CLI 与 FastAPI Studio Server；桌面端默认连接本地 agx serve，Enterprise 部分组件（Cluster Runtime 等）仍在规划或 MVP 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python SDK + agx CLI + Studio Server 三种开发入口，核心包 32 个直接依赖
- 15+ LLM 提供商适配，含响应缓存与故障转移路由
- MCP Hub 多服务器聚合与沙箱内 MCP 网关
- 分层记忆、GraphRAG 知识库与技能自演化生命周期

## 适用场景

- 构建多智能体协作与编排应用
- 搭建带记忆与知识库检索的智能体服务
- 在企业内网部署带治理与审计的智能体网关
- 长时间自主编码任务的编排与状态管理

## 场景标签

`Agent 框架` `多智能体` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L20: **AgenticX** provides a unified, scalable, production-ready agent technology stack. Developers can build directly w
> L26: - **AgenticX Core / Runtime**: Python SDK, Studio Server, and Agent Runtime for orchestration, tools, MCP, memory, 

## 星数曲线

```mermaid
xychart-beta
    title "DemonDamon/AgenticX 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1012 --> 1401
    line [1044, 1058, 1069, 1089, 1109, 1114, 1115, 1118, 1126, 1140, 1159, 1177, 1211, 1226, 1244, 1258, 1276, 1293, 1318, 1338, 1340, 1341, 1342, 1343, 1369, 1369]
```

2026-11-12 1,044 → 2026-12-11 1,369（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ceca9a107c80` · [字段定义](../../DATASET.md)*
