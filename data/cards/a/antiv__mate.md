# antiv/mate

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/antiv/mate) · [官网](https://antonijevic.rs/mate) · 个人维护

**面向开发者的自托管多智能体编排引擎，带控制台治理**

基于 Google ADK（或 LangGraph）的多智能体编排引擎：通过数据库驱动的配置与可视化画布构建 agent 层级，改动提示词、模型或权限无需改代码或重新部署。提供 RBAC、按美元计费的成本与预算控制、护栏、审计日志、评估套件与回归检测、Trace Replay、OpenAI 兼容 API 及每个 agent 的 MCP 服务暴露。自托管运行，默认 SQLite 数据库，提供 Docker 镜像与源码安装方式，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拖拽画布构建 agent 层级，配置存数据库、版本化、一键回滚
- RBAC、美元计费、预算告警/阻断、审计日志等生产治理能力
- 评估框架支持精确匹配/相似度/LLM-as-Judge 打分与回归 webhook
- 接入 Slack/Telegram/WhatsApp、嵌入式聊天组件、A2A 与 MCP 服务暴露

## 适用场景

- 在不改代码的情况下调整线上 agent 的提示词或模型
- 按团队/项目控制 agent 访问权限并追踪美元成本
- 上线前用评估套件对比模型与提示词变体，拦截回归
- 把 agent 层级以 MCP 服务或 OpenAI 兼容 API 接入现有系统

## 场景标签

`Agent 框架` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L1: # MATE — The Command Center for AI Agents
> L4: Self-hosted, on Google ADK or LangGraph, with any of 50+ LLM providers.
> L59: Without a control layer, every one of those is a code change, a commit, and a redeploy. **MATE is that control laye

## 星数曲线

```mermaid
xychart-beta
    title "antiv/mate 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-25"]
    y-axis "stars" 110 --> 114
    line [111, 112, 113, 112, 111, 113, 112, 113]
```

2026-11-26 111 → 2026-12-25 113（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0a15aa85db18` · [字段定义](../../DATASET.md)*
