# giancarloerra/SocratiCode

⭐ 3,390 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/giancarloerra/SocratiCode) · [官网](https://socraticode.cloud) · 个人维护

**给 AI 编程助手提供代码库语义理解与检索的 MCP 上下文引擎**

开源代码库上下文引擎，通过 MCP 服务器、Claude Code/Codex 原生插件或 VS Code 扩展接入各类 AI 编码助手。提供混合语义+BM25（RRF 融合）搜索、跨项目与分支感知检索、多语言依赖图与循环依赖可视化、18 种语言的符号级影响分析与调用流追踪、交互式 HTML 图谱查看器，以及数据库 schema/API 规范/基础设施配置等可搜索上下文。默认经 Docker 本地运行 Qdrant 与 Ollama，无需 API key，数据不出本机；支持可断点续传的批量索引与文件监听自动更新，宣称经手 4000 万行级企业仓库。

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

- 混合语义 + BM25（RRF 融合）代码搜索，AST 感知分块
- 18 种语言的多语言依赖图、符号级影响分析与调用流追踪
- 可断点续传的索引与文件监听自动增量更新，多分支/多仓库/多 Agent 共享单一索引
- 默认本地 Docker 化 Qdrant + Ollama 嵌入，无需 API key；可选 OpenAI/Google 云端嵌入

## 适用场景

- 让 Claude Code/Cursor 等 AI 助手在大型代码库中精准检索与导航
- 分析改动影响范围（blast radius）与跨模块调用链
- 将数据库、API 与基础设施配置纳入 AI 可查询的上下文

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L36: **One thing, done well: deep codebase intelligence with zero setup, no bloat, and full automation.** SocratiCode gi
> L110: SocratiCode can be installed as a native agent plugin, a VS Code editor extension, or a directly configured local 
> L44: The first Qdrant‑based MCP/Claude Plugin/Skill that pairs auto‑managed, zero‑config local Docker deployment with **

## 星数曲线

```mermaid
xychart-beta
    title "giancarloerra/SocratiCode 星数(近 20 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04"]
    y-axis "stars" 3351 --> 3393
    line [3362, 3363, 3354, 3368, 3370, 3372, 3374, 3375, 3377, 3380, 3381, 3382, 3380, 3381, 3383, 3385, 3390, 3389, 3390, 3390]
```

2026-11-01 3,362 → 2026-12-04 3,390（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `47e1a00ab3ab` · [字段定义](../../DATASET.md)*
