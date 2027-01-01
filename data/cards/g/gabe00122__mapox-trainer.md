# gabe00122/mapox-trainer

⭐ 17 · Python · 推送 2026-12-30 · [GitHub](https://github.com/gabe00122/mapox-trainer) · 个人维护

**用 Transformer 训练部分可观测多智能体 RL 的 JAX 框架**

提供基于 JAX 的训练框架，用 Transformer-over-time 架构（RoPE、pre-layer norm）在自定义部分可观测多智能体强化学习环境中训练智能体，测试记忆、规划、多任务学习与协作。内置 PPO 实现、多任务训练（task ID 嵌入）、Snapshot League 自博弈与联盟评估。JSON 配置训练，环境打包为独立 mapox 包；模型可导出 WebAssembly 在浏览器运行。安装需 Python 3.13+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Transformer-over-time 架构处理部分可观测性（RoPE、pre-layer norm、GQA、bfloat16）
- PPO 实现与多任务训练（单模型多环境、task ID 嵌入）
- Snapshot League 自博弈与联盟评估，多 checkpoint 同池对抗
- 环境可导出为 WebAssembly 在浏览器运行

## 适用场景

- 训练测试记忆与协作能力的多智能体 RL 智能体
- 在多个共享观察/动作空间的环境上做多任务训练
- 用联盟评估对比不同训练 run 的 checkpoint
- 把训练好的策略导出到浏览器演示

## 场景标签

`多智能体` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L3: This project provides a JAX-based framework for training Transformer-based agents in custom, partially observable mu
> L13: * **Transformer-based Agents**: Uses a Transformer-over-time architecture to handle partial observability. Uses upd

## 星数曲线

```mermaid
xychart-beta
    title "gabe00122/mapox-trainer 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6b0786187bfe` · [字段定义](../../DATASET.md)*
