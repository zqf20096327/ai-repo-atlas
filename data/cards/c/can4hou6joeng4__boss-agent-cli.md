# can4hou6joeng4/boss-agent-cli

⭐ 2,400 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**面向求职者/招聘者的 BOSS 直聘 CLI 与 MCP 工具集**

把 BOSS 直聘的职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人运行 `boss` 进入终端向导；Agent 通过 JSON 七键信封、`boss schema` 能力真源、MCP server（92 个工具）或 Python API 调用同一套 workflow。长流程受 timeout、retry、预算、checkpoint 与 stop 控制，命中平台风控即停止并返回恢复命令；AI 模型权重外置，支持本地模型接口。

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

- schema 驱动：stdout 仅输出七键 JSON 信封，`boss schema` 为能力真源
- MCP server 提供 92 个已实现工具，已发布到官方 MCP Registry
- 福利筛选按 AND 逻辑真实匹配并支持本地匹配分排序
- 可恢复采集：SQLite 断点 + 请求/详情/时长/重试预算约束

## 适用场景

- 按福利条件（如双休、五险一金）筛选并排序候选岗位
- 让 Agent 通过 MCP 代为执行搜索、投递等招聘流程
- 招聘者批量管理候选人搜索、招呼与简历接收下载

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L27: boss-agent-cli 把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人直接运行 `boss` 进入纯终端向导；Agent 使用 JSON、schema、MCP 或 Py
> L29: 对 Agent 而言，它是一个可发现、可约束、可恢复的招聘 harness：`boss schema` 暴露能力，七键信封统一结果，MCP 与 Python API 复用同一套 workflow，长流程受平台风控边界与预算约束。
> L67: - **Schema 驱动 + JSON 信封**：stdout 只输出 `{ok, schema_version, command, data, pagination, error, hints}` 七键信封，`boss sch

## 星数曲线

```mermaid
xychart-beta
    title "can4hou6joeng4/boss-agent-cli 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2277 --> 2411
    line [2288, 2293, 2304, 2301, 2304, 2305, 2312, 2322, 2325, 2328, 2327, 2338, 2344, 2351, 2355, 2356, 2358, 2361, 2367, 2370, 2372, 2377, 2386, 2387, 2394, 2400]
```

2026-11-24 2,288 → 2026-12-23 2,400（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `95a30a1dc556` · [字段定义](../../DATASET.md)*
