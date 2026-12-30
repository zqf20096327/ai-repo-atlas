# llmsyscore/llm-systems-manager

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/llmsyscore/llm-systems-manager) · 个人维护

**自托管仪表盘：监控与控制多台本地 LLM 服务器**

自托管的多机监控与控制平台，面向运维本地 LLM 推理服务的管理者：通过在一台 Linux 主机安装 dashboard、在各被管机器部署 agent，实时采集 slots、tokens/s、KV cache、GPU 功耗温度等指标并触发邮件/webhook/Discord 告警；提供自然语言 Tower 助手（提议动作需人工批准）、Benchmark/Autotune、Model Autopilot、能耗成本核算，以及一个将请求路由到对应机器的 OpenAI 兼容端点。支持脚本一键安装、Docker Compose、deb/rpm 包与 Homebrew，Windows 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多机 agent 架构：远程启停服务器、切换模型、编辑配置、读取日志与开终端
- OpenAI 兼容网关端点，按模型路由到对应机器
- Benchmark 与 Autotune：调节 context、KV cache、threads、speculative decoding
- Forecast 提前预警磁盘/内存/温度/吞吐异常，并核算每百万 token 推理成本

## 适用场景

- 统一监控多台跑 llama.cpp / vLLM 的本地推理机器
- 从浏览器远程切换模型、重启服务器与调参
- 对比各 GPU 机器的标准基准成绩与能耗成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: One self-hosted dashboard to monitor, control, benchmark and tune every machine that runs your local LLMs.
> L76: - **One API for every machine.** An OpenAI-compatible endpoint that routes each request to a machine serving that m

## 星数曲线

```mermaid
xychart-beta
    title "llmsyscore/llm-systems-manager 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-30"]
    y-axis "stars" 11 --> 16
    line [12, 14, 15, 15]
```

2026-12-01 12 → 2026-12-30 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `02021fdeb954` · [字段定义](../../DATASET.md)*
