# VectifyAI/PageIndex

⭐ 40,888 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/VectifyAI/PageIndex) · [官网](https://pageindex.ai) · 组织维护

**给开发者的无向量、基于推理的文档 RAG 检索引擎**

PageIndex 用层级树索引替代向量索引做长文档检索：索引阶段从 PDF 版面提取树结构并由基础模型补充摘要，检索阶段由 LLM agent 沿树推理定位页面后生成带页码引用的答案。以 Python SDK 提供，支持本地模式（文本 PDF、自带 LLM API key）与 PageIndex Cloud（扫描件/多模态、云端托管索引与存储、框级引用）。模型命名遵循 LiteLLM，可混用不同提供商。维护方 Vectify 同时提供 Page Search/Extract/Classify/Split 等 Cloud API 及 VPC/本地部署选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 22,16 位贡献者
- 涨星:近 1 天 **+84**(自 20261016 起算)
- 安装:pypi 包 `pageindex` 月下载 117,984
- 平台:— · 协议:MCP

## 能力要点

- 树索引 + LLM 推理检索，无向量数据库与切块
- 答案附页级引用（Cloud 支持页面证据框定位）
- 本地/云双模式 SDK，模型命名遵循 LiteLLM，可多提供商混用
- 可通过 agent 工具接入既有 agent，无需自设 chat 模型

## 适用场景

- 对财报、法律、监管文件等长专业文档做带引用的问答
- 用页搜索 API 只把相关页面送入 LLM 以降低 token 成本
- 让现有 agent 通过工具检索已索引的文档库

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L33: Inspired by AlphaGo, **PageIndex** replaces the vector index with a **hierarchical tree index** and lets an LLM **r
> L36: 2. **Retrieve**: agentically **search that tree** with LLM reasoning
> L212: `chat()` runs PageIndex's agent on your LLM: it finds the right pages, then writes the answer.

## 星数曲线

```mermaid
xychart-beta
    title "VectifyAI/PageIndex 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 39484 --> 41015
    line [39611, 40229, 40349, 40371, 40400, 40408, 40429, 40446, 40452, 40457, 40476, 40489, 40495, 40684, 40744, 40764, 40787, 40796, 40819, 40833, 40843, 40851, 40868, 40879, 40882, 40888]
```

2026-11-07 39,611 → 2026-12-07 40,888（+1,277）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `3c3c601d430d` · [字段定义](../../DATASET.md)*
