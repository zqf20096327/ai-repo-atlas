# Ad3bay0c/routex

⭐ 25 · Go · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Ad3bay0c/routex) · 个人维护

**给 Go 开发者的多智能体运行时：YAML 定义团队即可运行**

面向 Go 开发者的 AI agent 运行时：用 YAML 或纯 Go 代码定义多智能体团队（crew），运行时以 goroutine 和 channel 处理调度、并行、重试、内存与可观测性。调度器按依赖图做拓扑排序并行执行，监督者按重启预算决定重试或放弃。支持 CLI 与库两种使用方式，13 个内置工具（搜索、HTTP、文件、S3、翻译、图像生成等），可连接任意 MCP 工具服务器。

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

- goroutine/channel 实现 agent 并行与 Erlang 风格 OTP 监督树
- 依赖图拓扑调度，启动时检测循环依赖
- 每个 agent 可用不同 LLM 提供商与模型（多 LLM crew）
- 支持接入任意 MCP 服务器并自动发现工具

## 适用场景

- 在 Go 生产服务中运行多智能体任务编排
- 用 YAML 定义 agent 团队并按依赖图并行执行
- 通过本地 Ollama 免 API key 跑 agent 流程
- 将 agent 结果接入 HTTP 请求、消息队列等任意输入源

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: **A lightweight AI agent runtime for Go.**
> L17: Routex lets you build, run, and supervise multi-agent AI crews using the primitives Go developers already know — go

## 星数曲线

```mermaid
xychart-beta
    title "Ad3bay0c/routex 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-22 25 → 2026-12-21 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c99e532ee894` · [字段定义](../../DATASET.md)*
