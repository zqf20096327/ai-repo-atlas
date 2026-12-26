# llmware-ai/llmware

⭐ 14,824 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/llmware-ai/llmware) · [官网](https://llmware-ai.github.io/llmware/) · 组织维护

**面向企业本地 RAG 应用的统一开发框架**

提供模型目录（300+ 预打包量化模型，含 50+ 自研 SLIM/Bling/Dragon/Industry-Bert 微调模型）与 RAG 管线两大组件，覆盖文档解析、分块、嵌入、库索引、混合查询与 Prompt with Sources。面向企业流程自动化开发者在本地/边缘设备构建基于知识的 LLM 应用。支持 GGUF、OpenVINO、ONNXRuntime、ONNXRuntime-QNN、Pytorch 等多种推理后端，可在 Windows/Mac/Linux 笔记本运行，数据库从 SQLite/ChromaDB 快速起步，可扩展到 MongoDB+Milvus 集群。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 16.7 天,年发版 4,77 位贡献者
- 涨星:近 1 天 **-1**(自 20261016 起算)
- 安装:pypi 包 `llmware` 月下载 1,409
- 平台:WINDOWS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 模型目录统一访问 300+ 模型，含 50+ RAG 优化微调模型
- 集成解析、分块、嵌入、检索与 Prompt with Sources 的完整 RAG 管线
- 支持 GGUF/OpenVINO/ONNXRuntime-QNN 等本地推理后端与 Snapdragon NPU
- 内置 SLIM 函数调用模型的多模型 Agent（LLMfx）

## 适用场景

- 在笔记本本地搭建合同/发票等文档问答与分析流程
- 为私有知识库构建检索增强生成应用
- 用 SLIM 模型在 CPU 上运行多步骤 Agent 工作流
- 接入 Milvus/PGVector 等向量库扩展企业级知识检索

## 场景标签

`RAG` `文档解析` `文档问答` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: ## 🧰🛠️ Unified framework for building knowledge-based local, private, secure LLM-based applications
> L15:  2. **RAG Pipeline** - integrated components for the full lifecycle of connecting knowledge sources to generative A
> L17: By bringing together both of these components, `llmware` offers a comprehensive set of tools to rapidly build knowl

## 星数曲线

```mermaid
xychart-beta
    title "llmware-ai/llmware 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14813 --> 14827
    line [14820, 14819, 14820, 14819, 14818, 14821, 14819, 14816, 14814, 14815, 14816, 14817, 14819, 14818, 14819, 14820, 14822, 14826, 14824, 14825, 14824]
```

2026-11-27 14,820 → 2026-12-26 14,824（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `b931c06ef3e1` · [字段定义](../../DATASET.md)*
