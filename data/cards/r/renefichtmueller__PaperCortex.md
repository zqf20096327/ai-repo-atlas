# renefichtmueller/PaperCortex

⭐ 38 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/renefichtmueller/PaperCortex) · 个人维护

**为 Paperless-ngx 文档库提供本地 AI 语义搜索与票据提取**

以 MCP Server + Web UI 形式运行的工具：读取 Paperless-ngx 文档，用本地 Ollama 模型生成向量嵌入存入 SQLite，提供跨语言语义搜索、LLM 文档分类建议（类型/标签/往来方/摘要）、收据结构化提取、银行流水模糊匹配，以及面向德国税务的 DATEV（EXTF 格式）与通用 CSV 导出。全部处理在本地完成，无云端 API。前置条件为 Docker、运行中的 Paperless-ngx 实例与 Ollama，推荐 LLM 为 qwen2.5:14b。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议向 Claude Code 等代理暴露 5 个文档工具
- 本地 Ollama 嵌入 + SQLite 向量库实现跨语言语义搜索
- 收据提取厂商/金额/税率/行项目并自动匹配银行流水
- 生成 EXTF Buchungstapel 格式的 DATEV 导出文件

## 适用场景

- 用自然语言查询我的发票、合同和税务文档库
- 让 AI 建议文档类型和标签后再人工确认
- 把收据数据一键导出给德国税务师
- 把文档库作为知识源接入 MCP 兼容的 AI 工作流

## 场景标签

`语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: **PaperCortex** turns your Paperless-ngx document archive into an intelligent, queryable knowledge base — powered e
> L35: PaperCortex exposes all capabilities as an **MCP (Model Context Protocol) Server**, making it a first-class tool fo
> L33: Everything runs locally through Ollama. No document content ever leaves your network. No cloud APIs. No subscriptio

## 星数曲线

```mermaid
xychart-beta
    title "renefichtmueller/PaperCortex 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-26", "2026-11-30", "2026-12-07", "2026-12-08"]
    y-axis "stars" 31 --> 39
    line [32, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-08 32 → 2026-12-08 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `33b69e3b42e8` · [字段定义](../../DATASET.md)*
