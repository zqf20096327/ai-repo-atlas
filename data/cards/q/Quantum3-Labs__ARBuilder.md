# Quantum3-Labs/ARBuilder

⭐ 24 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Quantum3-Labs/ARBuilder) · [官网](https://arbuilder.app) · 组织维护

**面向 Arbitrum 开发者的 AI 代码生成 MCP 服务器**

以 MCP 服务器形式提供的 Arbitrum 生态开发助手，将自然语言提示转换为 Stylus 智能合约（Rust）、跨链 SDK 实现、全栈 dApp 及 Orbit 链部署辅助，共 19 个 MCP 工具、11 个资源、5 个提示。采用 RAG 管线（向量 + BM25 + cross-encoder 重排序）做上下文感知代码生成；数据来自 84 个策展源（文档页与 GitHub 仓库），支持按 SDK 版本分支检索与生成。可用官方托管服务（免费档 100 次/天）或自托管（Conda + Python，本地生成 ChromaDB 向量库）。仓库自 2026 年 12 月起停止维护，生成代码默认目标 stylus-sdk 0.10.0，未覆盖后续 SDK 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 MCP 工具覆盖合约生成、SDK 桥接、dApp 脚手架与 Orbit 链部署
- RAG 管线：向量 + BM25 混合检索 + cross-encoder 重排序
- 按 SDK 版本分支爬取与检索，generate_stylus_code/ask_stylus 支持 target_version 参数
- 提供托管服务与 OpenAI 兼容的 Chat Completions API（ReAct agent，14 个工具）

## 适用场景

- 用自然语言生成 Arbitrum Stylus（Rust）智能合约
- 在 Cursor/Claude Desktop 中通过 MCP 工具构建跨链桥与消息传递
- 生成 Orbit 链配置、部署与验证人管理脚本
- 搭建包含后端、索引器、预言机与前端的全栈 dApp

## 场景标签

`代码生成` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L20: AI-powered development assistant for the Arbitrum ecosystem. ARBuilder transforms natural language prompts into:
> L55: ARBuilder uses a **Retrieval-Augmented Generation (RAG)** pipeline with hybrid search (vector + BM25 + cross-encode
> L131: Capabilities: 19 tools, 11 resources, 5 prompts

## 星数曲线

```mermaid
xychart-beta
    title "Quantum3-Labs/ARBuilder 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `098bcd969f1e` · [字段定义](../../DATASET.md)*
