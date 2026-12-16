# study8677/repobrain

⭐ 1,365 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/study8677/repobrain) · [官网](https://github.com/study8677/repobrain/blob/main/docs/en/AGENT_CONTEXT.md) · 个人维护 · 中文 README

**为 AI 编码 agent 提供本地代码库知识与溯源问答**

跨 IDE 的仓库知识引擎：rb-refresh 部署多 agent 集群为每个模块生成知识文档，存于项目内 .repobrain/ 目录；rb-ask 将问题路由到对应模块 agent，回答附文件路径与行号。rb-context 支持一次查询跨多个 Git 仓库追踪 HTTP、RPC 与事件依赖，查询本身不调用模型。以 Claude Code、Codex CLI 原生插件及 MCP/CLI 方式接入 Cursor、Windsurf 等环境；要求 Python 3.10+ 与 Git，首次构建大仓库需较长时间并消耗所配置模型的调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 集群按模块生成知识文档，存于项目内 .repobrain/ 目录
- rb-ask 路由问题并给出带文件路径与行号的源码依据
- rb-context 一次查询跨仓库追踪 HTTP/RPC/事件依赖，无需调用模型
- 同一知识层被 Claude Code、Codex CLI、Cursor、Windsurf 等共享读取

## 适用场景

- 快速理解不熟悉的仓库并追问实现细节
- 让编码 agent 获得带出处的代码上下文而非全文 grep
- 跨仓库追踪 API 调用链与事件消费者
- 多人多 IDE 共享同一份项目知识库

## 场景标签

`多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L28: **Cross-IDE repository knowledge engine for grounded codebase Q&A.** Same `.repobrain/` knowledge layer reads in ev
> L126: |Native plugins|Claude Code, Codex CLI|Setup, refresh, and ask via slash commands.|
> L130: Platform-specific commands, JSON output, and MCP registration are documented in

## 星数曲线

```mermaid
xychart-beta
    title "study8677/repobrain 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1359 --> 1366
    line [1362, 1363, 1362, 1360, 1361, 1362, 1363, 1361, 1362, 1361, 1363, 1364, 1365, 1365]
```

2026-11-17 1,362 → 2026-12-16 1,365（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c5d78fcdaff1` · [字段定义](../../DATASET.md)*
