# tevfik/gleann

⭐ 49 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tevfik/gleann) · 个人维护

**为 AI 编码代理与终端用户提供本地 RAG 工作区与跨会话记忆**

用 Go 实现的本地 AI 工作区，提供代码库索引（含 AST 调用图）、语义搜索、终端 RAG 问答、PDF/表格文档抽取以及分层长期记忆（短期/中期/长期），通过 stdio MCP 服务器与 REST API 供 AI 编辑器与代理调用。单一 Go 二进制（约 34MB），无需 Python 虚拟环境与 Docker，全部本地运行。提供 lite/eif/full 三种构建变体，多模态与 A2A 协议标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Go 二进制（~34MB），零 Python 虚拟环境、零 Docker，本地运行
- 向量搜索结合 AST 代码图，支持调用方/被调方与影响面分析
- 分层长期记忆自动注入提示词，跨终端会话保留
- gleann install 一条命令为 17+ AI 平台注册 MCP 服务器

## 适用场景

- 让 AI 编辑器/代理通过 MCP 检索代码库与文档
- 在终端直接对代码库做语义搜索与 RAG 问答
- 为编码助手建立跨会话的架构决策记忆
- 索引 PDF/Markdown 技术文档并保留表格结构

## 场景标签

`RAG` `Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L9: **High-performance local AI workspace, codebase intelligence, and persistent cross-session memory for AI coding agen
> L71: ### 🤖 1. Supercharge Your AI Agent / Editor (MCP & A2A)
> L73: - **1-Click Setup**: Run `gleann install` to automatically register the Model Context Protocol (MCP) server across 

## 星数曲线

```mermaid
xychart-beta
    title "tevfik/gleann 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-28", "2026-12-07", "2026-12-08"]
    y-axis "stars" 40 --> 50
    line [41, 42, 43, 46, 47, 48, 49, 49]
```

2026-11-08 41 → 2026-12-08 49（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `5f5b871dce53` · [字段定义](../../DATASET.md)*
