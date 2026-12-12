# context-index/ContextIndex

⭐ 3 · C# · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/context-index/ContextIndex) · [官网](https://contextindex.ch) · 组织维护

**面向开发者与 AI 编程代理的离线代码知识引擎**

索引只读文件夹与 Git 仓库中的代码、文档和配置，生成带文件与行号引用的检索结果，并以知识图谱展示项目间关系。支持 C#/SQL/Dart 语义索引及 20 余种语言结构索引，混合 BM25 与本地多语言嵌入检索。可通过 Web UI、HTTP API、CLI 或 MCP 供用户和编程代理查询。当前为 beta 状态，需从源码（.NET 11 SDK）运行，发布版归档与 Docker 镜像尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代码/文档语义与结构索引，结果引用文件与行号
- BM25 与本地多语言嵌入的混合检索
- MCP server 供编程代理只读调用（stdio/HTTP，OAuth/API key）
- 可选 llama.cpp 本地模型（CPU/Vulkan GPU）作答并引用证据

## 适用场景

- 让 AI 编程代理通过 MCP 查询带出处的代码知识
- 自托管索引多个代码库并做跨项目影响分析
- 本地离线检索代码符号、端点与数据库表结构

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **ContextIndex is a source-available, offline-first knowledge engine for developers and AI coding agents.** It index
> L63: |**MCP server**|Read-only tools for coding agents over stdio or Streamable HTTP, with revocable API keys or OAuth.|

## 星数曲线

```mermaid
xychart-beta
    title "context-index/ContextIndex 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `895db733f4b5` · [字段定义](../../DATASET.md)*
