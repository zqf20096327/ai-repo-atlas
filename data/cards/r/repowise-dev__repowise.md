# repowise-dev/repowise

⭐ 8,366 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/repowise-dev/repowise) · [官网](https://repowise.dev) · 组织维护 · 中文 README

**为编程 agent 与开发者建本地代码库索引，减少重复读代码**

在本地对代码、git 历史、测试与决策做一次索引，通过 MCP 供 Claude Code、Codex、Cursor 等 agent 查询，替代逐文件 grep；同时提供本地仪表盘展示调用图、架构图、文件健康评分、变更风险、死代码与重构建议。索引与健康评分不调用 LLM、无需 API key；语义搜索可选接 ollama 嵌入模型。支持 29 种语言解析，另有云托管版与 PR 审查机器人。需 Python 3.11+、Git，仪表盘需 Node 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十个面向任务的 MCP 工具，一次调用返回调用者、风险、测试与原因
- 调用图覆盖 29 种语言，索引与健康评分零 LLM 调用、无需 API key
- 59 个确定性检测器生成 1-10 分文件健康评分并对照真实 bug 历史校验
- 从 ADR、注释、commit/PR 与 agent 会话中挖掘架构决策

## 适用场景

- 让编程 agent 不再每次任务都重新检索整个代码库
- 合并前评估某个 diff 会影响哪些调用方与测试
- 按修复优先级队列持续清偿技术债与死代码
- 跨仓库检查 API 契约破坏性变更

## 场景标签

`编码 Agent` `语义搜索` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L7:  Repowise indexes your code, git history, tests and decisions once, on your machine.
> L21: 29 languages · Claude Code, Codex, Cursor and any MCP host · free and open source
> L79: - Your agent gets **ten task-shaped MCP tools**. Ask about several files at once

## 星数曲线

```mermaid
xychart-beta
    title "repowise-dev/repowise 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 7846 --> 8413
    line [8034, 8051, 8060, 8071, 8086, 7893, 8097, 8105, 8116, 8127, 8132, 8141, 8150, 8156, 8170, 8179, 8178, 8186, 8194, 8201, 8231, 8271, 8322, 8344, 8352, 8366, 8366]
```

2026-10-29 8,034 → 2026-12-01 8,366（+332）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `edbf6e808bf1` · [字段定义](../../DATASET.md)*
