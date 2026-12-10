# datamllab/HarborRL

⭐ 468 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/datamllab/HarborRL) · 组织维护 · 中文 README

**训练工具使用型 agent 的轻量级强化学习框架**

面向可验证沙箱任务的 agentic 强化学习训练框架，将模型服务、轨迹生成、工具执行、验证器奖励与策略更新整合为单一可复现流水线。支持 Models×Algorithms×Tasks×Harnesses 四维组合：以 Qwen/GLM 为基座模型、GRPO/DAPO 为算法、200+ Harbor 格式任务（Terminal-Bench、SWE-Bench 等）、40+ harness 框架。CPU 开发环境无需 CUDA、Docker、模型权重；原生训练需另装后端栈（Slime、Megatron-LM、SGLang）。提供 CLI、本地 Web 控制台与 YAML 配置向导。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四维组合：Models×Algorithms×Tasks×Harnesses
- 200+ Harbor 格式任务与 40+ harness 框架
- CPU 开发安装无需 CUDA/Docker/模型权重
- CLI 与本地 Web 控制台两种操作界面

## 适用场景

- 对工具调用型 agent 做 GRPO/DAPO 强化学习训练
- 在沙箱化的编码任务基准上训练模型
- 本地演练 Hello World 了解 RL 训练流水线

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L29: HarborRL is a lightweight framework for training tool-using agents on verifiable, sandboxed tasks. It makes model s
> L31: HarborRL supports flexible combinations of **Models × Algorithms × Tasks × Harnesses (MATH)**:

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/HarborRL 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 165 --> 495
    line [192, 205, 214, 224, 239, 251, 265, 272, 273, 276, 282, 290, 304, 325, 332, 343, 354, 361, 373, 388, 402, 410, 423, 432, 447, 468]
```

2026-11-11 192 → 2026-12-10 468（+276）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7f3653b4dd54` · [字段定义](../../DATASET.md)*
