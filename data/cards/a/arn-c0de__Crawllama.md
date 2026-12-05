# arn-c0de/Crawllama

⭐ 108 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/arn-c0de/Crawllama) · 个人维护

**本地 AI 研究代理：结合 Ollama、网络搜索与 RAG 回答问题**

以 Python 实现的本地研究代理，通过多步工作流（Router→Search→Analyze→Follow-Up→Synthesize→Critique）结合网络搜索与 RAG 回答问题；默认依赖本地 Ollama 后端运行模型，可选接入云 LLM API。功能覆盖多跳推理、按查询复杂度自适应选择代理、OSINT 模块（邮箱/电话/IP 情报、12 个平台社交分析）、FastAPI REST API（40+ 端点）、插件系统与 TTL 缓存。需 Python 3.11+，安装后含虚拟环境约需 1.2–1.5 GB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 LangGraph 的多跳推理与按复杂度自适应的代理选择
- OSINT 模块：邮箱/电话/IP 情报与 12 个平台社交分析
- FastAPI REST API 提供 40+ 端点，支持插件动态加载
- 多源搜索（DuckDuckGo、Brave、Serper）与混合检索 RAG

## 适用场景

- 本地运行一个结合网络搜索与知识库的问答研究代理
- 对邮箱、电话、IP、社交账号做 OSINT 情报收集
- 通过 REST API 将问答代理集成到其他系统

## 场景标签

`网页抓取` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L14: **AI Research Agent with OSINT and Multi-Hop Reasoning**
> L22: A locally-capable AI research agent with advanced intelligence features (local processing requires a local LLM back
> L36: - **Multi-hop reasoning** – LangGraph-based agent with a multi-step workflow (Router → Search → Analyze → Follow-Up

## 星数曲线

```mermaid
xychart-beta
    title "arn-c0de/Crawllama 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 105 --> 111
    line [109, 106, 109, 110, 109, 110, 108, 108]
```

2026-11-02 109 → 2026-12-05 108（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `531b27a3261d` · [字段定义](../../DATASET.md)*
