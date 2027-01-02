# KathanModh259/latent-gate

⭐ 26 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/KathanModh259/latent-gate) · [官网](https://kathanmodh259.github.io/latent-gate/) · 个人维护

**MCP 服务器：在 AI 读取前压缩日志/JSON/文档以省 token**

以 MCP 服务器形式提供的上下文压缩工具：在 AI 读取日志、JSON、文档和网页前对其进行确定性压缩，输出不大于输入，代码块、URL 与引号字符串逐字节保留，支持 lossless/balanced/aggressive 三档与 token 预算。核心优化工具离线运行、无需 API key、无需 Ollama；图像描述与本地 LLM 压缩等工具则依赖 Ollama。提供 Claude Code/Claude Desktop 一行接入、Python API、FastAPI REST API、CLI、Docker 部署及 Prometheus/Grafana 监控栈。许可证为 Proprietary。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性压缩：同输入恒同输出，输出不大于输入，代码块/URL/引号字符串逐字节保留
- 核心 MCP 工具（read_file_optimized/optimize_text/count_tokens）离线运行、无需 Ollama 与 API key
- 支持 Claude Code、Claude Desktop、Cursor、Cline、Continue、Zed 等客户端接入
- 提供 REST API、Docker Compose 全栈部署与 Prometheus/Grafana 监控面板

## 适用场景

- 让 Claude 读取大日志文件时减少上下文 token 消耗
- 在接入 LLM 前压缩长 prompt、对话或 RAG 文档
- 本地离线压缩图像为简短场景描述以降低 API 调用成本
- 通过 REST API 把压缩能力集成到 Web 应用

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **An MCP server that shrinks logs, JSON, docs and web pages before your AI reads them — offline, deterministic, in ~
> L100: LatentGate plugs into Claude as an MCP server. Its optimizer tools work **offline, with no
> L140: |Tool|Needs Ollama|What it does|

## 星数曲线

```mermaid
xychart-beta
    title "KathanModh259/latent-gate 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-04 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `349d68120abc` · [字段定义](../../DATASET.md)*
