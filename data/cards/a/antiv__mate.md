# antiv/mate

⭐ 113 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/antiv/mate) · [官网](https://antonijevic.rs/mate) · 个人维护

**自托管多 Agent 编排控制层：仪表盘改提示词/模型无需重新部署**

基于 Google ADK（也支持 LangGraph）构建的自托管多 Agent 编排引擎：通过数据库驱动的配置让 Agent 层级、提示词、模型选择在 Web 仪表盘上直接修改并即时生效，每次变更带版本记录与一键回滚。提供 RBAC 按代理控权、美元计价的用量与预算告警（Slack/Discord/email/webhook）、评测套件与回归检测、Trace Replay、内嵌聊天组件与 OpenAI 兼容 API，每个 Agent 可作为 MCP 服务器暴露。默认 SQLite 存储，Docker 镜像或源码运行，需 Python 3.10+。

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

- 拖拽画布构建 Agent 层级，配置存数据库、变更版本化可回滚
- RBAC、美元成本核算、预算阻断与审计日志等生产治理功能
- 评测框架（exact match/相似度/LLM-as-Judge）与回归 webhook
- OpenAI 兼容 API、A2A、每个 Agent 亦可作为 MCP 服务器

## 适用场景

- 生产环境不停机调 Agent 提示词或换模型
- 多团队共用 Agent 平台时按代理做权限与预算管控
- 上线前用评测套件对比模型与提示词版本
- 通过仪表盘追踪每个 Agent 的成本与调用明细

## 场景标签

`Agent 框架` `多智能体` `模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L4: Self-hosted, on Google ADK or LangGraph, with any of 50+ LLM providers.
> L59: Without a control layer, every one of those is a code change, a commit, and a redeploy. **MATE is that control laye
> L72: A drag-and-drop canvas where you create agents, draw parent→child connections, and attach tools without writing JSO

## 星数曲线

```mermaid
xychart-beta
    title "antiv/mate 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-05"]
    y-axis "stars" 91 --> 115
    line [95, 93, 110, 111, 112, 111, 110, 111, 112, 113, 113]
```

2026-11-02 95 → 2026-12-05 113（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ddb58b284ff4` · [字段定义](../../DATASET.md)*
