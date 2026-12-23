# lucidrains/mimic-video

⭐ 125 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lucidrains/mimic-video) · 个人维护

**Mimic-Video 论文的 PyTorch 实现：视频-动作模型驱动机器人控制**

lucidrains 对 Mimic-Video 论文（Video-Action Models for Generalizable Robot Control Beyond VLAs）的独立实现，以 pip 包形式提供。提供视频条件动作模型 MimicVideo，支持 π₁ 风格 MoT 价值/Q 预测、连续分位数优势条件化与测试时 QGF 采样；可替换视频骨干为 MiniMax H3（基于 Qwen3-VL 隐层状态与整流流），支持音频条件输入与 LIBERO 数据集训练，并附带自包含 2D 环境的 CPU 端验证脚本。面向机器人学习研究者，引用对应论文及十余篇相关工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MimicVideo 模型：视频条件动作生成，含 prompt、joint_state 输入
- 可选 MoT 价值/Q 预测、优势分位数条件化与测试时 QGF
- 可替换视频骨干为 MiniMax H3 wrapper，支持 LoRA 微调
- LIBERO 数据集训练支持与 CPU 可运行的玩具验证环境

## 适用场景

- 复现或研究 Mimic-Video 视频-动作模型方法
- 在 LIBERO 基准上训练机器人操作策略
- 用 2D 视觉到达环境快速验证优势条件化机制

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of Mimic-Video, Video-Action Models for Generalizable Robot Control Beyond VLAs
> L22: import torch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/mimic-video 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 124 --> 126
    line [125, 125]
```

2026-11-24 125 → 2026-12-23 125（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `91d6295207f8` · [字段定义](../../DATASET.md)*
