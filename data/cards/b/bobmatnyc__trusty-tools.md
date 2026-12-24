# bobmatnyc/trusty-tools

⭐ 24 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bobmatnyc/trusty-tools) · [官网](https://trustytools.dev) · 个人维护

**面向开发者的 Rust AI 工具生态工作区：搜索/记忆/分析/审查/多代理编排**

统一 Rust Cargo 工作区，整合 trusty-* 系列 AI 开发工具：混合代码搜索（BM25+向量+知识图谱）、长期记忆存储、代码分析 sidecar、LLM 驱动的 GitHub PR 审查，以及 MPM 多代理编排平台。各组件以 MCP server、守护进程与 CLI 形式提供，可接入 Claude Code/Claude Desktop。入口为 Architect 会话，安装器自动完成各 crate 部署，Architect 按请求代为配置。安装器支持 Linux x86_64/arm64；trusty-analyze 依赖 trusty-search 作为硬运行时依赖。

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

- 混合代码搜索：BM25+向量+知识图谱经 RRF 融合，多项目索引
- 长期记忆存储：HNSW 向量索引+fastembed 嵌入，附 Svelte UI
- LLM PR 审查服务：默认 dry-run，需 --live 才发布评论
- PM 式多代理编排，暴露 MCP server 给 Claude Code 会话

## 适用场景

- 为本地多项目代码库建立机器级混合搜索索引
- 让多个 Claude Code 会话按 PM 模式协同处理编码任务
- 自动审查 GitHub PR 并结合代码上下文给出结构化结论
- 为开发上下文、笔记、代码片段提供语义检索记忆库

## 场景标签

`Agent 记忆` `编码 Agent` `语义搜索` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: Unified Rust workspace consolidating the entire trusty-* AI tooling ecosystem.
> L6: It combines code search, memory, analysis, orchestration, review, and
> L76: sessions, relays hooks, and exposes an MCP server to Claude Code sessions,

## 星数曲线

```mermaid
xychart-beta
    title "bobmatnyc/trusty-tools 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-13", "2026-12-22", "2026-12-24"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 24, 24]
```

2026-11-25 22 → 2026-12-24 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d8e3228f0ae4` · [字段定义](../../DATASET.md)*
