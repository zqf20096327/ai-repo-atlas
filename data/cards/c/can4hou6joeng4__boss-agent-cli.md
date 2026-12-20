# can4hou6joeng4/boss-agent-cli

⭐ 2,386 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**BOSS 直聘求职/招聘 CLI 与 MCP harness：Agent 可调用的结构化工具集**

面向 BOSS 直聘的 schema 驱动 CLI 与 MCP harness：覆盖职位搜索、福利/HR 活跃度筛选、候选池整理、简历与 AI 求职增强（JD 分析、简历优化、模拟面试）、可恢复采集与招聘者候选人处理。真人走终端向导；Agent 通过 JSON 七键信封、boss schema、MCP（92 个工具）或 Python API 调用同一 workflow。长流程受 timeout、retry、预算、checkpoint 与平台风控 stop 控制；采集需额外安装 crawl extra，AI 模型权重外置、支持本地模型 OpenAI 兼容接口。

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

- schema 驱动：boss schema 为能力真源，可导出 openai-tools/anthropic-tools/mcp-tools 定义
- MCP server 提供 92 个工具，已发布到官方 MCP Registry
- 福利筛选按 AND 逻辑真实匹配并支持本地匹配分排序
- 可恢复采集：SQLite 断点 + 预算约束 + 安全点停止

## 适用场景

- 让 Claude 等 MCP 宿主 Agent 代为搜索和筛选 BOSS 直聘职位
- 求职前做 JD 分析、简历定向优化与模拟面试
- 批量采集职位数据并导出 CSV/XLSX 做离线对比复盘
- 招聘者侧自动化候选人搜索与招呼流程

## 场景标签

`AI 助手` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: *🤖 BOSS 直聘的 schema-driven CLI + MCP harness —— 真人终端向导 · Agent 能力发现 · 双角色工作流 · 可恢复执行。*
> L29: 对 Agent 而言，它是一个可发现、可约束、可恢复的招聘 harness：`boss schema` 暴露能力，七键信封统一结果，MCP 与 Python API 复用同一套 workflow，长流程受平台风控边界与预算约束。
> L30: 它不是通用 Agent 运行时：接入方负责规划与工具选择，本项目负责执行招聘领域的命令和有状态流程。

## 星数曲线

```mermaid
xychart-beta
    title "can4hou6joeng4/boss-agent-cli 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2274 --> 2396
    line [2284, 2286, 2288, 2293, 2304, 2301, 2304, 2305, 2312, 2322, 2325, 2328, 2327, 2338, 2344, 2351, 2355, 2356, 2358, 2361, 2367, 2370, 2372, 2377, 2386]
```

2026-11-21 2,284 → 2026-12-20 2,386（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `80ee10c9caf8` · [字段定义](../../DATASET.md)*
