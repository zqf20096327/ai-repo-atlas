# Mattbusel/tokio-prompt-orchestrator

⭐ 61 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Mattbusel/tokio-prompt-orchestrator) · [官网](https://mattbusel.github.io/tokio-prompt-orchestrator/) · 个人维护

**给并行 AI agent 队列用的 Rust LLM 网关与重试花费控制代理**

用 Rust 编写的 OpenAI 兼容 LLM 网关/代理，面向运行大量并行 agent 的团队：对重复 prompt 在本地直接返回（去重后不再发上游请求）、以美元而非次数为单位预先预留重试预算、带熔断器防止供应商故障时持续烧钱。提供 Docker 镜像、Helm chart、crates.io crate、预编译 CLI（retry-trace，Homebrew/Scoop 安装）及 GitHub Actions 工作流做离线预算压测。README 说明其只服务单模型并忽略请求中的 model/temperature/max_tokens 参数，功能范围与 LiteLLM 不同。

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

- 以美元为单位的重试预算，调用前预留花费，4xx 不重试
- 重复 prompt 去重后直接在代理层返回，不再向上游发请求
- OpenAI 兼容代理，客户端只需设置 OPENAI_BASE_URL 无需改代码
- 提供 Docker/Helm/Cargo 与预编译 retry-trace CLI 及 GitHub Actions 工作流

## 适用场景

- 多人并行跑几十个 agent 时控制 API 重试花费
- 在 Rust worker 中嵌入重试花费限制器
- 发布前离线回放供应商故障场景测试预算策略
- 统计 agent 日志中重复调用浪费的 token 和费用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Cap retry spending during provider outages. Stress-test a shared dollar limit in Rust, deduplicate repeated prompts 
> L71: **Agents repeat themselves. *The bill shouldn't.*** A drop-in, OpenAI-compatible proxy built for fleets of agents. 
> L81: then `export OPENAI_BASE_URL=http://127.0.0.1:8080/v1` · your OpenAI client now goes through it, no code change · A
> L156: LiteLLM does far more: 100+ providers, per-request model and parameters, tools, virtual keys. This one serves one 

## 星数曲线

```mermaid
xychart-beta
    title "Mattbusel/tokio-prompt-orchestrator 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-19"]
    y-axis "stars" 60 --> 63
    line [62, 61, 61]
```

2026-11-20 62 → 2026-12-19 61（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f6a3fb9087c8` · [字段定义](../../DATASET.md)*
