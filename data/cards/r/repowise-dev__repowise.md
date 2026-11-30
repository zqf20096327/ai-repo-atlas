# repowise-dev/repowise

⭐ 8,366 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/repowise-dev/repowise) · [官网](https://repowise.dev) · 组织维护 · 中文 README

**为编码 Agent 与开发者建立本地代码库索引的 MCP 工具**

本地索引代码、git 历史、测试与决策，通过 MCP 供 Claude Code、Codex、Cursor 等 Agent 查询，减少重复读文件；同时提供浏览器仪表盘，展示调用图（29 种语言）、文件健康评分（59 个确定性检测器）、变更影响面、死代码、重构计划与从 ADR/提交中挖掘的架构决策。核心分析零 LLM 调用、无需 API key；可选接入 ollama 做本地语义搜索。通过 uv/pipx 安装，仪表盘需 Node 20+；另有 repowise.dev 托管版与 PR 审查机器人。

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

- 十类任务型 MCP 工具，一次查询返回调用者、风险、测试与归属
- 29 种语言调用图、健康评分、死代码检测，零 LLM 调用且无需 API key
- 支持本地 ollama 嵌入的语义搜索（可选）
- 从 ADR、注释、提交、PR 与 Agent 会话中挖掘并追踪架构决策

## 适用场景

- 让编码 Agent 直接查索引而不逐个 grep 文件
- 评估 PR 变更风险并确定应运行的测试
- 生成代码库 wiki 文档并检测文档漂移
- 排定技术债修复优先级与安全删除死代码

## 场景标签

`语义搜索` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  Repowise indexes your code, git history, tests and decisions once, on your machine.
> L44: The agent installs Repowise, indexes the repo with no API key, connects itself to
> L122: Cited answers and charts from the dashboard, or the same answers through MCP for

## 星数曲线

```mermaid
xychart-beta
    title "repowise-dev/repowise 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 7846 --> 8413
    line [7930, 8034, 8051, 8060, 8071, 8086, 7893, 8097, 8105, 8116, 8127, 8132, 8141, 8150, 8156, 8170, 8179, 8178, 8186, 8194, 8201, 8231, 8271, 8322, 8344, 8352, 8366]
```

2026-10-28 7,930 → 2026-11-30 8,366（+436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a6564ed1e31b` · [字段定义](../../DATASET.md)*
