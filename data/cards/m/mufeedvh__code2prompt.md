# mufeedvh/code2prompt

⭐ 7,804 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mufeedvh/code2prompt) · [官网](https://code2prompt.dev) · 个人维护

**把代码库转换为单一 LLM 提示词的 CLI 工具**

Rust 编写的 CLI 工具，读取代码库并按 .gitignore 与 glob 过滤规则生成结构化提示词，支持 Handlebars 模板定制、token 计数估算、Git diff/日志集成，并提供交互式 TUI。除 CLI 外提供 Rust 核心库、Python SDK（PyPI）与 MCP Server 四种形态，可将本地代码库以服务形式提供给 agentic 应用读取；另提供 Agent Skill 供编码 agent 安装使用以减少探索往返。源码构建需 Git、Rust 与 Cargo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/TUI 双模式生成提示词，支持 Handlebars 模板
- Python SDK 与 MCP Server 形态，可接入 RAG 管线与 agentic 应用
- 支持 Imports/Calls 调用图导出（Mermaid/JSON，entity-map 特性）
- 并行逐文件 token 计数与 token 分布分析

## 适用场景

- 为 ChatGPT 等模型手动准备代码库上下文
- 通过 MCP Server 让 agent 读取本地代码库
- 用 Agent Skill 减少编码 agent 的仓库探索往返
- 将调用/导入关系图嵌入自定义提示词模板

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Code2Prompt** is a powerful context engineering tool designed to ingest codebases and format them for Large Langu
> L147: |🧱 Core Library Rust Core Badge|💻 CLI Tool CLI Badge|🐍 Python SDK Python SDK Badge|🤖 MCP Server MCP Server Badge|
> L149: |The internal, high-speed library responsible for secure file traversal, respecting `.gitignore` rules, and struct

## 星数曲线

```mermaid
xychart-beta
    title "mufeedvh/code2prompt 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7771 --> 7808
    line [7774, 7777, 7776, 7777, 7779, 7782, 7784, 7785, 7787, 7788, 7791, 7793, 7795, 7800, 7799, 7801, 7802, 7801, 7805, 7803, 7804]
```

2026-12-03 7,774 → 2027-01-01 7,804（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b04fa3459c92` · [字段定义](../../DATASET.md)*
