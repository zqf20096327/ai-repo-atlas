# ccebelenski/localagents

⭐ 26 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ccebelenski/localagents) · 个人维护

**MCP server：把编码 agent 任务分派给本地模型执行**

为 Claude Code 或 OpenCode 提供 run_agent 工具的 MCP server：每次调用在本地工作树启动一个无头 agent 会话，其 API 流量指向用户自建的 llama.cpp、vLLM、Strata、Basalt 或 Maya 服务器；协调模型撰写任务简报并核验结果，本地模型执行具体工作。内置 shim 层记录请求并抹平各本地服务器差异（含上下文溢出），所有结果写入 SQLite 数据库，附带 Web monitor 展示服务器与任务状态。依赖 Python 3.12+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Claude Code / OpenCode 的 agent 会话流量转发到本地推理服务器
- 每次调用读取服务器实际上下文窗口与 slot 占用状态
- shim 层记录全部请求并处理各后端行为差异
- SQLite 记录任务结果，附带 Web monitor 与 status line

## 适用场景

- 用本地模型承担编码 agent 的日常修改与测试任务
- 让两个本地 agent 按约定接口并行构建包的两部分
- 通过 Web monitor 观察本地推理服务器与在跑任务的状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: localagents is an MCP server that gives Claude Code or OpenCode a `run_agent` tool. Each
> L7: default or an OpenCode one, except its API traffic goes to a llama.cpp, vLLM, Strata,
> L165: `/v1/chat/completions` for OpenCode jobs. llama.cpp, Strata, Basalt, Maya and vLLM serve both. Beyond that, what l

## 星数曲线

```mermaid
xychart-beta
    title "ccebelenski/localagents 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-15", "2026-12-18", "2027-01-02"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-03 23 → 2027-01-02 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e3e25a340f60` · [字段定义](../../DATASET.md)*
