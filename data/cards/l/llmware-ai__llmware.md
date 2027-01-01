# llmware-ai/llmware

⭐ 14,825 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/llmware-ai/llmware) · [官网](https://llmware-ai.github.io/llmware/) · 组织维护

**面向企业的本地 RAG 应用开发框架与模型目录**

llmware 提供构建知识型本地/私有 LLM 应用的统一框架，包含两部分：300+ 模型目录（量化 GGUF、OpenVINO、ONNX 格式，含 50+ 自研 SLIM/Bling/Dragon/Industry-Bert 微调模型，并接入 OpenAI、Anthropic、Google 云端模型）与覆盖解析、分块、嵌入、检索到提示的 RAG Pipeline 组件。支持文本/语义/混合/元数据查询、Prompt with Sources 溯源、函数调用 Agent，数据库从 SQLite/ChromaDB 开箱即用到 MongoDB/Milvus 集群。通过 pip 安装，示例可在笔记本上运行。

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

- 300+ 模型统一目录，含 50+ RAG 优化自研小模型（1-7B）
- 支持 GGUF、OpenVINO、ONNXRuntime、ONNXRuntime-QNN（高通 NPU）、Pytorch 等推理后端
- 集成文档解析/OCR/表格提取与知识库构建的完整 RAG 流水线
- 支持 3 种文本数据库与 11 种向量数据库的组合配置

## 适用场景

- 在企业内网本地部署基于私有文档的 RAG 问答
- 对合同、发票等文档做解析、提取与分析
- 在笔记本/边缘设备上用小模型跑 RAG 工作流
- 用 SLIM 模型搭建多步函数调用 Agent

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11:  `llmware` has two main components:
> L15:  2. **RAG Pipeline** - integrated components for the full lifecycle of connecting knowledge sources to generative A
> L17: By bringing together both of these components, `llmware` offers a comprehensive set of tools to rapidly build knowl

## 星数曲线

```mermaid
xychart-beta
    title "llmware-ai/llmware 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14813 --> 14827
    line [14821, 14819, 14816, 14814, 14815, 14816, 14817, 14819, 14818, 14819, 14820, 14822, 14826, 14824, 14825, 14824, 14826, 14825, 14825]
```

2026-12-03 14,821 → 2027-01-01 14,825（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1133d3241d1b` · [字段定义](../../DATASET.md)*
