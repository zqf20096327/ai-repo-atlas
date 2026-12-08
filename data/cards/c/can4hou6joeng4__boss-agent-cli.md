# can4hou6joeng4/boss-agent-cli

⭐ 2,338 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**面向真人与 AI Agent 的 BOSS 直聘求职 CLI**

将职位发现、福利筛选、本地候选池、投递沟通与招聘者链路统一到一个 Python CLI。真人通过终端向导操作，Agent 通过 JSON 信封、boss schema 能力自描述、MCP（90 个工具）或 Python API 调用同一套 workflow 与状态。内置 AI 求职功能（JD 分析、简历润色、模拟面试等），本地模型权重外置，支持 OpenAI 兼容接口。长流程受 timeout、retry、预算、checkpoint 与平台风控边界约束，状态存于本地 ~/.boss-agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 七键信封输出与 boss schema 能力真源，适配 CLI 编排/Shell Agent/MCP/Python SDK
- 福利关键词 AND 真实匹配筛选与 HR 活跃度筛选
- 本地 AI 求职功能：JD 分析、简历润色、候选池匹配、模拟面试等
- 可恢复采集：SQLite 断点、预算约束、增量导出 JSON/CSV/XLSX

## 适用场景

- 用 AI Agent 帮我按福利条件筛选岗位并管理投递
- 本地运行 AI 做 JD 分析和简历定向优化
- 招聘者用命令行处理候选人搜索与简历接收

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L25: boss-agent-cli 把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人直接运行 `boss` 进入纯终端向导；Agent 使用 JSON、schema、MCP 或 Py
> L27: 对 Agent 而言，它是一个可发现、可约束、可恢复的招聘 harness：`boss schema` 暴露能力，七键信封统一结果，MCP 与 Python API 复用同一套 workflow，长流程受平台风控边界与预算约束。
> L41: - **Schema 驱动 + JSON 信封**：stdout 只输出 `{ok, schema_version, command, data, pagination, error, hints}` 七键信封，`boss sch

## 星数曲线

```mermaid
xychart-beta
    title "can4hou6joeng4/boss-agent-cli 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 2190 --> 2351
    line [2203, 2206, 2212, 2217, 2220, 2221, 2224, 2225, 2228, 2238, 2281, 2284, 2286, 2288, 2293, 2304, 2301, 2304, 2305, 2312, 2322, 2325, 2328, 2327, 2338, 2338]
```

2026-11-08 2,203 → 2026-12-08 2,338（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `33bd2c4bb4e4` · [字段定义](../../DATASET.md)*
