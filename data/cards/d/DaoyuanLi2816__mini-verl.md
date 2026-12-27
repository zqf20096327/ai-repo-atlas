# DaoyuanLi2816/mini-verl

⭐ 316 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/DaoyuanLi2816/mini-verl) · [官网](https://daoyuanli2816.github.io/mini-verl/) · 个人维护 · 中文 README

**单 GPU 运行 PPO/GRPO/蒸馏的 verl 兼容训练库**

将 verl 的 RL 训练工作流适配到单张 NVIDIA GPU 上运行的独立 Apache-2.0 项目：以分时复用方式在同一 GPU 上顺序执行 actor、critic、reference、reward、teacher 各阶段，支持 PPO、GRPO、on-policy distillation，另提供 SFT、DPO、离线 KD 原生配方。可复用 verl 配置树与 Hydra overrides，支持断点精确恢复、适配器导出与多 GPU scale-out，附各 GPU 架构的实测显存数据与兼容性矩阵。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 GPU 分时复用运行 PPO/GRPO/on-policy 蒸馏
- 直接复用 verl 配置树与 Hydra overrides
- 断点恢复覆盖模型、优化器、数据位置与随机状态
- 内置 vLLM RL rollout 后端与模型导出（export-merged/scale-out）

## 适用场景

- 在消费级显卡上跑通 LLM 强化学习对齐实验
- 把已有 verl 多卡配置迁移到单卡本地环境
- 用教师模型对学生模型做 on-policy 蒸馏
- 中断的实验从 checkpoint 精确恢复继续训练

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: **verl for a single GPU.**
> L16: Run PPO, GRPO and on-policy distillation on one NVIDIA GPU — from consumer RTX
> L126: miniVERL is an independent Apache-2.0 project for single-GPU NVIDIA CUDA

## 星数曲线

```mermaid
xychart-beta
    title "DaoyuanLi2816/mini-verl 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-27"]
    y-axis "stars" 312 --> 317
    line [313, 314, 315, 316, 316]
```

2026-11-28 313 → 2026-12-27 316（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4fc5ead0e73d` · [字段定义](../../DATASET.md)*
