# microsoft/EnvOpt

⭐ 70 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/microsoft/EnvOpt) · [官网](https://microsoft.github.io/EnvOpt/) · 组织维护

**为 agent 策略自动构建训练环境并用在线 RL 提升其表现的框架**

EnvOpt 通过迭代闭环提升 agent 策略模型：将策略的失败轨迹分析为行为图，据此规划并定位目标环境，由编码 agent 构建、审查、探测环境，再用在线 RL 在通过的任务上训练策略，并将评估结果回灌下一轮。报告在 τ²-Bench、BFCL-v4、AppWorld 上对 Qwen3-4B 平均提升 16.2 分。运行要求 Linux + NVIDIA GPU、Docker 与 codex CLI、vLLM 与 slime/Megatron Python 环境，并通过 OpenAI 兼容 API 端点调用模型。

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

- 行为图分析→环境规划→构建审查→RL 训练→评估的迭代闭环
- 支持 τ²-Bench、BFCL、AppWorld 多基准联合训练与 OOD 迁移评估
- 本地 API 转发器持有 API key，不挂载进 agent 容器
- 支持中断续跑（--resume）与 checkpoints/实验日志发布在 Hugging Face

## 适用场景

- 为工具调用 agent 策略做后训练强化
- 按策略弱点自动生成针对性训练环境
- 在多个 tool-use 基准上联合优化并检验泛化

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L16: EnvOpt improves a policy model by building training environments for it. Each iteration:
> L44: - One Linux machine with NVIDIA GPUs
> L130: EnvOpt is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent syste

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/EnvOpt 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 75
    line [13, 17, 18, 23, 28, 40, 44, 46, 48, 50, 54, 55, 57, 61, 62, 63, 64, 70, 70]
```

2026-12-04 13 → 2027-01-01 70（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `dc793155992d` · [字段定义](../../DATASET.md)*
