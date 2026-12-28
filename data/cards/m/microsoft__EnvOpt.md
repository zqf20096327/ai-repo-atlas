# microsoft/EnvOpt

⭐ 64 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/microsoft/EnvOpt) · [官网](https://microsoft.github.io/EnvOpt/) · 组织维护

**为 agent 策略自动构建训练环境的自进化训练框架**

EnvOpt 通过闭环迭代改进 agent 策略模型：数据 agent 将策略的失败轨迹分析为行为地图，规划并使用编码 agent 构建、审查、探测针对性的工具使用训练环境，再用在线 RL 训练策略并评估，循环往复。报告在 Qwen3-4B 上于 τ²-Bench、BFCL-v4、AppWorld 三个基准平均提升 16.2 分。要求 Linux + NVIDIA GPU、Docker、codex CLI、vLLM 与 slime/Megatron 环境及 OpenAI 兼容 API 端点。属 Microsoft Research 的 AgentOpt 系列，MIT 许可。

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

- 失败轨迹→行为地图→环境规划→RL 训练的闭环流程
- 编码 agent 构建/审查/探测训练环境（内环 build-review 循环）
- 支持多基准联合优化与跨基准迁移评估
- 本地 API 转发器持有密钥，密钥不进入 agent 容器

## 适用场景

- 对工具使用型 agent 策略做在线 RL 后训练
- 按策略弱点自动生成针对性的工具使用训练环境
- 在多个 agent 基准上做联合训练与迁移评估

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L16: EnvOpt improves a policy model by building training environments for it. Each iteration:
> L130: EnvOpt is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent syste

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/EnvOpt 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 8 --> 69
    line [13, 17, 18, 23, 28, 40, 44, 46, 48, 50, 54, 55, 57, 61, 62, 63, 64, 64]
```

2026-12-04 13 → 2026-12-28 64（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e4f96b944c69` · [字段定义](../../DATASET.md)*
