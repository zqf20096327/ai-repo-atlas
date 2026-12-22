# can4hou6joeng4/boss-agent-cli

⭐ 2,394 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**BOSS 直聘求职/招聘的 CLI 与 MCP harness，供真人与 Agent 使用**

把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 Python CLI：真人运行 `boss` 进入终端向导，Agent 通过 JSON 信封、`boss schema`、MCP（92 个工具）或 Python API 调用同一套 workflow 与状态。AI 部分提供 JD 分析、简历润色、模拟面试等命令，本地模型权重外置、经 OpenAI 兼容接口调用。长流程受预算、checkpoint 与平台风控停止控制；批量采集需额外安装 `[crawl]` extra，登录需浏览器 CDP 配合。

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

- MCP server 提供 92 个已实现工具，已发布到官方 MCP Registry
- 福利筛选按 AND 逻辑真实匹配并支持本地匹配分排序
- 七键 JSON 信封 + `boss schema` 能力真源，支持 openai-tools/anthropic-tools/mcp-tools 导出
- AI 功能支持 Ollama/vLLM OpenAI 兼容接口，模型权重外置

## 适用场景

- 用 CLI 搜索职位、按福利和 HR 活跃度筛选候选岗位
- 让 Claude 等 MCP 宿主 Agent 代为执行求职或招聘 workflow
- 本地离线做 JD 分析、简历优化和模拟面试
- 招聘者批量处理候选人搜索与简历接收下载

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L27: boss-agent-cli 把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人直接运行 `boss` 进入纯终端向导；Agent 使用 JSON、schema、MCP 或 Py
> L66: - **AI 求职增强 + 本地模型**：JD 分析、简历润色、定向优化、关键词建议、候选池匹配、模拟面试、沟通指导；本地模型权重外置，支持 Ollama/vLLM OpenAI 兼容接口 —— `ai analyze-jd` `

## 星数曲线

```mermaid
xychart-beta
    title "can4hou6joeng4/boss-agent-cli 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2278 --> 2404
    line [2288, 2293, 2304, 2301, 2304, 2305, 2312, 2322, 2325, 2328, 2327, 2338, 2344, 2351, 2355, 2356, 2358, 2361, 2367, 2370, 2372, 2377, 2386, 2387, 2394]
```

2026-11-23 2,288 → 2026-12-22 2,394（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b7e3144b262b` · [字段定义](../../DATASET.md)*
