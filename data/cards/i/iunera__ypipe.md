# iunera/ypipe

⭐ 16 · HTML · 推送 2026-12-21 · [GitHub](https://github.com/iunera/ypipe) · [官网](https://ypipe.com) · 组织维护

**给企业与开发者的本地一体化 AI 平台：捆绑推理引擎、模型与 MCP 运行时**

YPipe 是一个本地优先、可离线运行的神经符号 AI 平台，以单一自包含 Java 可执行程序交付。捆绑推理运行时（llama.cpp、whisper.cpp、stable-diffusion.cpp、sherpa-onnx）、21+ 本地模型（800M–32B）与 Node.js、Python(uv)、JBang MCP 运行时，无需外部依赖。机制上由 ypipe Manifold Engine 在 CPU 上对符号实体、语义关系与前置规则做确定性推理，配合 compact 本地模型执行多步 MCP 工具调用；提供声明式 KnowledgePipes RAG、可视化 SmartPipes 多模态流水线，可发布为 Web 表单、REST webhook 或 MCP 工具。支持桌面、Web 与 headless/Docker 模式；分 Community 与 Enterprise Edition。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 8 个原生推理运行时与 21+ 本地模型，零外部依赖
- Manifold Engine 符号推理层执行确定性多步 MCP 工具链与护栏
- KnowledgePipes 声明式 RAG：H2 / PostgreSQL pgvector / MariaDB Vector 与 Zero-ETL SQL
- 工作流一键发布为 Web 表单、REST webhook 与 MCP 工具，并提供防篡改审计日志

## 适用场景

- 在离线/隔离环境中运行本地 LLM 与多模态流水线
- 对私有文档和在线 SQL 表做本地 RAG 问答
- 零终端配置安装 17+ MCP 蓝本并治理 compact 模型的工具调用
- 面向医疗、金融、公共部门等受监管场景留存执行审计记录

## 场景标签

`RAG` `推理引擎` `工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L8: **YPipe is the Sovereign Local-First Neuro-Symbolic AI Platform (neurosymbolic AI) built for real data workflows, no
> L95: Manage 21+ curated local models and 8 self-contained native inference runtimes (`llama.cpp`, `whisper.cpp`, `stable
> L105: * **UI Mode, Headless & Web Mode:** Run YPipe natively in **UI Mode** on Windows, macOS, and Linux, open the full 

## 星数曲线

```mermaid
xychart-beta
    title "iunera/ypipe 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `069debde1674` · [字段定义](../../DATASET.md)*
