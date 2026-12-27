# bobmatnyc/trusty-tools

⭐ 24 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/bobmatnyc/trusty-tools) · [官网](https://trustytools.dev) · 个人维护

**给 AI 开发者的多智能体工具套件：代码搜索/记忆/审查/编排**

统一 Rust workspace，整合 trusty-* 系列 AI 开发工具：混合代码搜索（BM25+向量+知识图谱融合）、长期记忆存储、静态代码分析、GitHub PR 审查与多智能体编排。各组件以 MCP server、守护进程与 CLI 形式提供，通过 Architect 会话与安装脚本统一配置，支持 Linux x86_64/arm64 与 macOS，经 cargo 或 install.sh 安装。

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

## 能力要点

- 混合代码搜索：BM25+向量+知识图谱经 RRF 融合，MCP server 暴露
- 长期记忆存储：HNSW 向量索引 + fastembed 嵌入，带 Svelte UI
- LLM 代码审查服务，经 AWS Bedrock 或 OpenRouter 调用，默认 dry-run
- PM 式多智能体编排（trusty-mpm），TUI 面板与 Telegram bot

## 适用场景

- 在多项目中通过 Architect 会话统一管理 AI 编码工具配置
- 跨机器为多个代码库建立混合语义索引并做意图路由查询
- 自动审查 GitHub PR 并生成结构化评审意见
- 为 Claude Code 会话接入记忆与搜索的 MCP 工具

## 场景标签

`Agent 记忆` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: Unified Rust workspace consolidating the entire trusty-* AI tooling ecosystem.
> L62: |trusty-search|Machine-wide hybrid code search — BM25 + vector + KG fusion, MCP server|`tctl install trusty-search`
> L76: sessions, relays hooks, and exposes an MCP server to Claude Code sessions,

## 星数曲线

```mermaid
xychart-beta
    title "bobmatnyc/trusty-tools 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-22", "2026-12-27"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 24, 24]
```

2026-11-28 22 → 2026-12-27 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8900236c1f27` · [字段定义](../../DATASET.md)*
