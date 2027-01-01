# czg1225/PEAR-Go

⭐ 87 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/czg1225/PEAR-Go) · 组织维护

**面向机器人操作研究者的低成本强化学习 robot-use agent 训练框架**

PEAR-Go 是一个直接控制机械臂的 robot-use agent 训练与评测框架，配套 27B VLM 模型（PEAR-Go-27B-LIBERO）与 LIBERO-Atomic 数据集。通过三个方法降低强化学习成本：Atomic-Task Training 将演示切分为带多个起始状态的原子任务、Thinking Allowance Reward 限制思考配额、Action-aware Context Dropping 在推理时裁剪子任务上下文。代码基于 PEAR/veRL/vLLM/Ray，提供安装、训练、评测脚本，在 LIBERO 等 4 个基准上评测。训练需要 8×B200 GPU 的机器，评测需 CUDA 13 驱动的 Linux x86_64 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段强化学习训练流程，逐阶段从上一阶段权重启动
- LIBERO-Atomic 数据集含 12,492 个原子任务（抓取/放置/其他）
- 推理端 ACD 可在不重训的情况下将每轮上下文再压缩 42–69%
- ACD 以单文件 acd.py 提供给任意对接 OpenAI 兼容服务器的 agent 使用

## 适用场景

- 复现论文中 LIBERO 系列与 RoboLab-120 基准的评测结果
- 用原子任务+RL 训练自己的机械臂控制模型
- 在自己的 VLM agent 项目中引入 ACD 上下文裁剪策略

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L51: A robot-use agent is a general reasoning model that controls a robot directly. In each turn it gets the state of th
> L73: A 27B vision-language model that controls a Franka arm directly. It is the final model of the three training stages

## 星数曲线

```mermaid
xychart-beta
    title "czg1225/PEAR-Go 星数(近 12 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 90
    line [52, 58, 65, 76, 78, 81, 82, 83, 84, 86, 87, 87]
```

2026-12-19 52 → 2027-01-01 87（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d311d1eb7fd4` · [字段定义](../../DATASET.md)*
