# can4hou6joeng4/boss-agent-cli

⭐ 2,344 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**求职者与招聘者用 CLI/MCP 操作 BOSS 直聘全流程**

面向真人与 AI Agent 双受众的 BOSS 直聘命令行工具：真人运行 `boss` 进入终端向导，Agent 通过 MCP、subprocess JSON 或 Python SDK 调用同一套 workflow。功能覆盖职位搜索与 8 维筛选、福利 AND 匹配、HR 活跃度过滤、本地候选池、简历投递沟通、招聘者候选人处理与可恢复批量采集。stdout 仅输出七键 JSON 信封，`boss schema` 为能力真源，可导出 openai-tools/anthropic-tools/mcp-tools 定义；长流程受预算、checkpoint 与 stop 控制，命中平台风控即停止并返回恢复命令。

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

- 39 个顶层命令 + 15 个招聘者子命令，`boss schema` 暴露能力目录
- 福利筛选按 AND 逻辑真实匹配并支持本地匹配分排序
- 七键 JSON 信封 + 结构化错误码（code/recoverable/recovery_action）
- 批量采集含 SQLite 断点与预算/停止控制，导出脱敏

## 适用场景

- 用福利筛选和 HR 活跃度过滤精准找岗位再投递
- 让 Claude 等 Agent 通过 MCP 代为执行搜索与沟通
- 招聘者批量处理候选人、简历与职位管理
- 可恢复的批量采集并导出 CSV/XLSX 做离线复盘

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L25: boss-agent-cli 把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人直接运行 `boss` 进入纯终端向导；Agent 使用 JSON、schema、MCP 或 Py
> L42: - **Schema 驱动 + JSON 信封**：stdout 只输出 `{ok, schema_version, command, data, pagination, error, hints}` 七键信封，`boss sch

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a5b5002322a8` · [字段定义](../../DATASET.md)*
