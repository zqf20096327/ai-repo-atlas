# can4hou6joeng4/boss-agent-cli

⭐ 2,440 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/can4hou6joeng4/boss-agent-cli) · [官网](https://can4hou6joeng4.github.io/boss-agent-cli/) · 个人维护 · 中文 README

**面向求职者与招聘者的 BOSS 直聘 CLI/MCP 工具**

把 BOSS 直聘的职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 Python CLI。真人运行 `boss` 进入终端向导；Agent 通过 JSON 七键信封、MCP server（92 个工具）或 Python API 调用同一套 workflow，`boss schema` 为能力真源。长流程受 timeout、retry、预算、checkpoint 和平台风控停止控制；模型权重外置，AI 能力经 OpenAI 兼容接口接入本地或远程模型。需 Python ≥ 3.11，浏览器操作依赖 CDP。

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

- Schema 驱动：39 个顶层命令 + 92 个 MCP 工具，支持 openai-tools/anthropic-tools/mcp-tools 格式导出
- 福利筛选与 HR 活跃度筛选（--welfare AND 匹配、--active 分档）
- AI 求职增强：JD 分析、简历润色、模拟面试等，支持 Ollama/vLLM OpenAI 兼容接口
- 可恢复采集：SQLite 断点、预算约束、饱和保护与 stop 控件

## 适用场景

- 在终端里搜索并筛选 BOSS 直聘职位、维护本地候选池
- 让 Agent 通过 MCP 调用招聘领域 workflow 并可恢复执行
- 招聘者批量处理候选人搜索、招呼与简历接收
- 用本地模型做简历润色与模拟面试

## 场景标签

`浏览器自动化` `AI 写作` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L27: boss-agent-cli 把职位发现、福利筛选、本地简历与 AI、投递沟通、招聘者候选人处理和可恢复采集统一到一个 CLI。真人直接运行 `boss` 进入纯终端向导；Agent 使用 JSON、schema、MCP 或 Py
> L75: - **AI 求职增强 + 本地模型**：JD 分析、简历润色、定向优化、关键词建议、候选池匹配、模拟面试、沟通指导、回复建议；本地模型权重外置，支持 Ollama/vLLM OpenAI 兼容接口 —— `ai config` 
> L76: - **Schema 驱动 + JSON 信封**：机器模式输出 `{ok, schema_version, command, data, pagination, error, hints}` 七键信封；`stats` / `ex

## 星数曲线

```mermaid
xychart-beta
    title "can4hou6joeng4/boss-agent-cli 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2311 --> 2451
    line [2322, 2325, 2328, 2327, 2338, 2344, 2351, 2355, 2356, 2358, 2361, 2367, 2370, 2372, 2377, 2386, 2387, 2394, 2400, 2405, 2406, 2411, 2410, 2411, 2436, 2440, 2440]
```

2026-12-03 2,322 → 2027-01-02 2,440（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9e18fa06165c` · [字段定义](../../DATASET.md)*
