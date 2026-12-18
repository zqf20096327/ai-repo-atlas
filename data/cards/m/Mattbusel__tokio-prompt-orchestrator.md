# Mattbusel/tokio-prompt-orchestrator

⭐ 61 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Mattbusel/tokio-prompt-orchestrator) · [官网](https://mattbusel.github.io/tokio-prompt-orchestrator/) · 个人维护

**面向 Agent 集群的 Rust LLM 代理：重复提示去重、按美元限额控制重试**

用 Rust 编写的 OpenAI 兼容 LLM 代理，定位为 agent 集群的前置网关：相同提示只向上游发送一次，重试预算以美元而非次数计，并在调用前预留支出额度。通过设置 OPENAI_BASE_URL 即可接入，无需改代码；支持 Anthropic、OpenRouter、Groq、vLLM 等上游。提供 Docker 镜像、Helm chart 与 cargo crate 三种部署方式，附带 burn 子命令审计 agent 日志中的重复调用与无上限重试。README 声明仅服务单模型，忽略请求中的 model/temperature/max_tokens 参数。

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

- 重复提示去重：相同提示只发一次上游请求
- 重试预算按美元计，调用前预留支出上限
- 兼容 OpenAI 接口，客户端改 BASE_URL 即接入
- 提供 burn 工具审计 agent 日志与重试配置

## 适用场景

- 运行大量编码 agent 时降低重复提示的 API 开销
- 为代理设置美元预算上限控制重试成本
- 审计 agent 日志找出重复调用与无上限重试

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Agents repeat themselves. *The bill shouldn't.*** A drop-in, OpenAI-compatible proxy built for fleets of agents. I
> L92: LiteLLM does far more: 100+ providers, per-request model and parameters, tools, virtual keys. This one serves one m

## 星数曲线

```mermaid
xychart-beta
    title "Mattbusel/tokio-prompt-orchestrator 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-10", "2026-12-18"]
    y-axis "stars" 60 --> 63
    line [61, 62, 61, 61]
```

2026-11-19 61 → 2026-12-18 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d56585f00d7c` · [字段定义](../../DATASET.md)*
