# giancarloerra/SocratiCode

⭐ 3,409 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/giancarloerra/SocratiCode) · [官网](https://socraticode.cloud) · 个人维护

**给 AI 助手提供代码库语义理解与检索的 MCP 引擎**

开源代码库上下文引擎，以 MCP 服务器、Claude Code 插件、OpenAI Codex 插件或 VS Code 扩展形式运行，为 AI 助手提供混合语义+BM25（RRF 融合）代码检索、多语言依赖图、符号级影响分析与调用流追踪、交互式 HTML 图谱查看器，以及数据库 schema/API 规格/基础设施配置等可检索上下文。零配置：默认本地 Docker 托管 Qdrant 与 Ollama，本地嵌入无需 API key；也支持 OpenAI/Gemini 云端嵌入与外部 Qdrant。要求 Node.js 18.17+；macOS/Windows 大型仓库 Docker 无法用 GPU，需原生 Ollama 获得加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合语义 + BM25（RRF 融合）代码检索，覆盖 18 种语言
- 多语言依赖图、循环依赖可视化与符号级影响分析（blast-radius 与调用流）
- 文件监听自动增量更新索引，支持断点续索引与多分支/多仓库/多 Agent 共享索引
- 提供数据库 schema、API 规格、基础设施配置等可检索上下文工件

## 适用场景

- 让 AI 助手在大型企业代码库中做语义检索与架构影响分析
- 多 Agent 并行开发时共享同一份代码库索引
- 可视化浏览跨仓库依赖图与循环依赖
- 让 AI 检索数据库结构与 API 文档辅助开发

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L36: **One thing, done well: deep codebase intelligence with zero setup, no bloat, and full automation.** SocratiCode gi
> L44: The first Qdrant‑based MCP/Claude Plugin/Skill that pairs auto‑managed, zero‑config local Docker deployment with **

## 星数曲线

```mermaid
xychart-beta
    title "giancarloerra/SocratiCode 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3389 --> 3406
    line [3390, 3392, 3397, 3399, 3402, 3403, 3405, 3403, 3401, 3402, 3401, 3403, 3402, 3404, 3404]
```

2026-12-04 3,390 → 2027-01-02 3,404（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `552c137ebe37` · [字段定义](../../DATASET.md)*
