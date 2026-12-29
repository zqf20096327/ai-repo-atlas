# informatique-cdc/retro-doc

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/informatique-cdc/retro-doc) · 组织维护

**给已有代码库自动生成文档与结构洞察的工具**

面向已有代码库的自动化追溯文档工具：上传源码 zip 后运行多步分析流水线，逐文件抽取 AST、CFG、DFG 图并生成摘要，结果通过 Cytoscape 交互式图浏览器、LangChain+Azure AI Search 驱动的 RAG 聊天机器人，以及 DeepAgents 自主多步深度分析（可导出 PDF）三种方式探索。后端 FastAPI、前端 Angular 21、分析管道为 Azure Durable Functions；完整流水线、聊天与深度分析均要求 LLM 端点、嵌入模型和 Azure AI Search，且后者无本地模拟方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上传 zip 逐文件抽取 AST/CFG/DFG 图
- 基于 Cytoscape 的交互式图浏览器
- RAG 聊天机器人与 DeepAgents 自主深度分析（PDF 导出）
- Microsoft Entra ID 多用户认证与共享仓库访问

## 适用场景

- 为缺少文档的存量代码库补齐结构文档
- 以问答方式探索被分析的代码库
- 提交自由查询做多步骤深度代码分析

## 场景标签

`RAG` `聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Retro-Doc analyzes existing codebases to automatically generate documentation and structural insights. Upload a zip
> L25: - **RAG chatbot** — Ask questions about the analyzed codebase in a conversational interface, powered by LangChain w
> L94: > An LLM endpoint is required for the full analysis pipeline (graph extraction + documentation generation), the RAG

## 星数曲线

```mermaid
xychart-beta
    title "informatique-cdc/retro-doc 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c29372f1811e` · [字段定义](../../DATASET.md)*
