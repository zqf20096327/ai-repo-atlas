# can4hou6joeng4/boss-agent-cli

⭐ 2,436 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**BOSS 直聘求职/招聘的 CLI 与 MCP 工具集，供真人与 Agent 使用**

面向 BOSS 直聘的 schema 驱动 CLI 与 MCP harness，统一职位发现、福利筛选、本地简历、投递沟通、招聘者候选人处理与可恢复采集。真人直接运行 `boss` 进入终端向导；Agent 通过 JSON 七键信封、`boss schema` 能力真源、MCP server（92 个工具）或 Python API 调用同一套 workflow。长流程受 timeout、retry、预算、checkpoint 与 stop 控制，命中平台风控时停止并返回恢复命令。AI 部分提供 JD 分析、简历润色、模拟面试等命令，模型权重外置，通过 OpenAI 兼容接口接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `boss schema` 暴露 39 个顶层命令 + 16 个招聘者子命令，可导出 openai-tools/anthropic-tools/mcp-tools 定义
- MCP server 提供 92 个已实现工具，已发布到官方 MCP Registry
- 福利筛选按 AND 逻辑真实匹配并支持本地匹配分排序，HR 活跃度按档位过滤
- 采集任务带预算控制、SQLite 断点与安全停止点

## 适用场景

- 求职者批量搜索职位并按福利条件筛选、整理候选池
- 通过 MCP 让 Agent 代为执行搜索、打招呼、投递等招聘流程
- 招聘者搜索和接收候选人简历、管理职位与沟通
- 离线检查平台能力与诊断登录、CDP 状态

## 场景标签

`Agent 框架` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L27: boss-agent-cli 把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人直接运行 `boss` 进入纯终端向导；Agent 使用 JSON、schema、MCP 或 Py
> L66: - **AI 求职增强 + 本地模型**：JD 分析、简历润色、定向优化、关键词建议、候选池匹配、模拟面试、沟通指导、回复建议；本地模型权重外置，支持 Ollama/vLLM OpenAI 兼容接口 —— `ai config` 
> L67: - **Schema 驱动 + JSON 信封**：stdout 只输出 `{ok, schema_version, command, data, pagination, error, hints}` 七键信封，`boss sch

## 星数曲线

```mermaid
xychart-beta
    title "can4hou6joeng4/boss-agent-cli 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2292 --> 2449
    line [2305, 2312, 2322, 2325, 2328, 2327, 2338, 2344, 2351, 2355, 2356, 2358, 2361, 2367, 2370, 2372, 2377, 2386, 2387, 2394, 2400, 2405, 2406, 2411, 2410, 2411, 2436]
```

2026-12-01 2,305 → 2026-12-31 2,436（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3f7f4eefdb22` · [字段定义](../../DATASET.md)*
