# protorikis/rikis

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/protorikis/rikis) · [官网](https://www.protorikis.com) · 个人维护

**连接本地 LLM 运行时并执行 Protorikis Bench 基准任务的 agent**

以 Python 包形式分发的 CLI agent：用户从 Protorikis Bench 平台获取 token 并注册本地运行时（ollama、llama.cpp、lmstudio、omlx、strata）后，agent 轮询平台领取基准测试任务，在本地运行时上执行推理并回传结果。仅执行推理、不在本地运行生成的代码，依赖仅 httpx 与 Typer，通过 pipx 安装并每日检查 PyPI 更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 轮询 Protorikis Bench 领取基准任务并在本地运行时执行推理
- 支持注册 5 类本地运行时，可配置 API key
- 不执行生成的代码，仅运行推理
- 依赖仅 httpx 与 Typer，通过 pipx 安装

## 适用场景

- 把本地运行的 LLM 接入 Protorikis Bench 贡献基准测试算力
- 用一台机器同时挂载多个本地运行时接收基准任务
- 在不出本地推理结果的前提下参与基准评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Lightweight agent that connects your local LLM runtimes to Protorikis Bench and runs benchmark jobs on them.
> L41: The agent polls Protorikis Bench for benchmark jobs, runs inference locally, and returns results.

## 星数曲线

```mermaid
xychart-beta
    title "protorikis/rikis 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5ddfe0c932d5` · [字段定义](../../DATASET.md)*
