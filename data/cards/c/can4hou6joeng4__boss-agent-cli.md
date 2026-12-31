# can4hou6joeng4/boss-agent-cli

⭐ 2,436 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**BOSS 直聘求职/招聘 CLI 与 MCP harness：真人向导+Agent 双用**

面向 BOSS 直聘平台的 schema 驱动 CLI 与 MCP harness：真人运行 boss 进入终端向导，Agent 通过 JSON 信封、MCP（92 个工具）或 Python API 调用同一套 workflow。功能覆盖职位搜索、福利筛选、HR 活跃度过滤、本地候选池、可恢复采集（SQLite 断点+预算控制）、招聘者候选人处理，以及 JD 分析/简历润色/模拟面试等 AI 命令。长流程受平台风控停止、超时与预算约束；批量采集需安装额外 extra，Docker 镜像不含浏览器，需登录操作须在宿主机完成。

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

- schema 驱动：boss schema 暴露 39 个顶层命令，七键 JSON 信封统一输出
- MCP server 提供 92 个工具，已发布至官方 MCP Registry
- AI 求职增强命令支持 Ollama/vLLM OpenAI 兼容本地模型接口
- 可恢复采集：SQLite 断点、预算约束与风控停止控制

## 适用场景

- 用命令行搜索并按福利/HR 活跃度筛选 BOSS 直聘岗位
- 让 MCP 宿主中的 Agent 代为执行职位发现与投递沟通流程
- 批量采集职位数据并导出 JSON/CSV/XLSX 产物
- 本地模型辅助 JD 分析与简历润色

## 场景标签

`AI 助手` `浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L27: boss-agent-cli 把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人直接运行 `boss` 进入纯终端向导；Agent 使用 JSON、schema、MCP 或 Py
> L29: 对 Agent 而言，它是一个可发现、可约束、可恢复的招聘 harness：`boss schema` 暴露能力，七键信封统一结果，MCP 与 Python API 复用同一套 workflow，长流程受平台风控边界与预算约束。
> L76: - **Schema 驱动 + JSON 信封**：机器模式输出 `{ok, schema_version, command, data, pagination, error, hints}` 七键信封；`stats` / `ex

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `65bb77a71190` · [字段定义](../../DATASET.md)*
