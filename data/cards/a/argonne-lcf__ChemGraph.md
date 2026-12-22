# argonne-lcf/ChemGraph

⭐ 177 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/argonne-lcf/ChemGraph) · [官网](https://argonne-lcf.github.io/ChemGraph/) · 组织维护

**面向计算化学与材料科学工作流的 agent 框架**

ChemGraph 是基于 LangGraph、ASE、RDKit 与 MCP 构建的 agent 框架，将自然语言请求连接到分子构建、模拟、分析与报告工具。支持 CLI、Python、Streamlit 界面与 MCP server 四种使用方式，内置单 agent、多 agent、分子对接、RAG 等 6 种工作流，默认本地 ASE 计算器（EMT/MACE），可选 TBLite、UMA、对接与 XANES 扩展，并支持在 ALCF Polaris、Aurora 等 HPC 系统上分布式执行。需要 Python 3.11+，README 提醒需人工复核生成的计算输入与结论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言驱动分子构建、模拟、分析与报告的完整流程
- 6 种工作流：single_agent/main_agent/multi_agent/docking/rag/xanes
- 可作为 MCP server 向任意 MCP 客户端暴露化学工具
- 支持 ALCF Polaris、Aurora 等 HPC 分布式执行

## 适用场景

- 用自然语言让 AI 构建 SMILES 分子并做能量优化计算
- 对配体-受体进行 AutoDock Vina 分子对接工作流
- 通过 MCP 把化学工具接入其他 agent 系统
- 在超算集群上编排分布式化学模拟任务

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L13: ChemGraph is an agent framework for computational chemistry and materials
> L15: simulation, analysis, and reporting tools built with LangGraph, ASE, RDKit,
> L18: Use it from the command line, Python, a Streamlit web interface, or as an MCP

## 星数曲线

```mermaid
xychart-beta
    title "argonne-lcf/ChemGraph 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 171 --> 178
    line [172, 173, 174, 175, 176, 177, 177]
```

2026-11-23 172 → 2026-12-22 177（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a8d5639978a8` · [字段定义](../../DATASET.md)*
