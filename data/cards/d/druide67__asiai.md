# druide67/asiai

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/druide67/asiai) · 个人维护

**给 Mac 用户的 LLM 推理引擎基准测试与监控 CLI**

面向 Apple Silicon Mac 的多引擎 LLM 基准与监控 CLI：跨 Ollama、LM Studio、mlx-lm、llama.cpp 等引擎对同一模型做标准化压测，报告 tok/s、TTFT、功耗与稳定性；提供引擎自动探测、系统监控（SQLite 存储）、launchd 后台守护、Web 仪表盘、多机 fleet 管理、社区排行榜与引擎推荐。含工具调用可靠性、指令遵循与语言保持等质量模式，以及 MCP server（14 个工具）供 AI agent 集成。安装依赖已装好的本地推理引擎，仅支持 macOS/Apple Silicon。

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

- 跨引擎标准化基准（tok/s、TTFT、功耗、稳定性，SPEC 中位数）
- Agentic 模式测量 prefix cache 复用；质量模式测工具调用可靠性与指令遵循
- 系统监控守护进程、Web 仪表盘与多机 fleet 管理（Bearer 认证 + 审计日志）
- MCP server 提供 14 个工具供 Claude Code/Cursor 等 agent 接入

## 适用场景

- 在多台 Mac 上对比不同推理引擎跑同一模型的速度与功耗
- 为多轮 agent 工作负载挑选 prefix cache 复用表现好的引擎
- 长期监控本机推理指标并生成可分享的基准卡片
- 管理多台 Mac 组成的推理节点集群与引擎版本升级

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Apple Silicon AI — Multi-engine LLM benchmark & monitoring CLI
> L21: **asiai** compares inference engines side-by-side on your Mac. Load the same model on Ollama and LM Studio, run `as

## 星数曲线

```mermaid
xychart-beta
    title "druide67/asiai 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-18", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-11-30 12 → 2026-12-29 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5223ae484510` · [字段定义](../../DATASET.md)*
