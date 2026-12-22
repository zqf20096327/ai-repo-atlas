# ccebelenski/localagents

⭐ 26 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ccebelenski/localagents) · 个人维护

**把 Claude Code 编码代理的杂活委派给本地模型的 MCP 服务器**

以 MCP 服务器形式为 Claude Code 或 OpenCode 提供 run_agent 工具：每次调用在工作树中启动一个无头代理会话，其 API 流量指向用户自建的 llama.cpp、vLLM、Strata、Basalt 或 Maya 服务器，协调模型写任务简报并检查结果，本地模型执行工作。内置 shim 层抹平各本地服务器差异并记录每次请求，结果存入 SQLite 供事后读取；附带 Web 监视器查看服务器与任务状态，含状态栏与子代理配置。要求 Python 3.12+、uv 及可用的本地推理服务器。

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

- 为 Claude Code / OpenCode 提供 run_agent MCP 工具，委派任务到本地模型
- 读取各服务器真实上下文窗口与槽位占用，含 /v1/models、/props、/slots、/metrics 探测
- shim 层记录全部请求并处理上下文溢出等本地服务器差异，结果存入 SQLite
- Web 监视器与状态栏展示任务、缓存命中与吞吐数据

## 适用场景

- 让本地大模型承担编码代理的子任务，减少付费 token 消耗
- 两个本地代理按约定接口并行构建包的两部分
- 在自有 GPU 硬件上运行代理任务并监控服务器状态

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: localagents is an MCP server that gives Claude Code or OpenCode a `run_agent` tool. Each
> L7: default or an OpenCode one, except its API traffic goes to a llama.cpp, vLLM, Strata,
> L31: servers do differently, context overflows included (what the shim does). Every result is recorded in one SQLite

## 星数曲线

```mermaid
xychart-beta
    title "ccebelenski/localagents 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-23 22 → 2026-12-22 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `505604062f92` · [字段定义](../../DATASET.md)*
