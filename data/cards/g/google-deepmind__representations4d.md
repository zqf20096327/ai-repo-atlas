# google-deepmind/representations4d

⭐ 442 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/google-deepmind/representations4d) · 组织维护

**DeepMind 4D 视觉表征模型库：跟踪/深度/位姿估计等任务**

Google DeepMind 官方的 4D 时空视觉任务基础模型集合，包含六个方向：Scaling 4D Representations（自监督视频 MAE 缩放至 22B 参数）、MooG（脱离像素网格的对象中心视频表征）、RVM（循环视频掩码自编码器）、Omnivorous DINOv2（多模态对齐后训练）、GenCeption（基于 WAN 2.1 扩散骨干的文本驱动多任务感知模型）与 Frozen Forecasting 统一评测框架。提供 venv + pip 安装方式、多个 Colab 推理/评测演示，并公开从 34M 到 14B 参数的模型检查点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开源 MooG、RVM、GenCeption 等多个视频表征模型的检查点（34M–14B 参数）
- 提供深度估计、点/框跟踪、分割跟踪、关键点预测等任务的 Colab 演示
- GenCeption 单模型经文本提示处理深度/法线/位姿/分割/关键点多任务
- Frozen Forecasting 提供视频模型预测能力的统一评测框架

## 适用场景

- 下载预训练检查点做视频跟踪或深度估计推理
- 复现自监督视频表征学习研究并评测下游任务
- 用 Colab 快速跑通 4D 视觉任务的推理演示

## 场景标签

`多模态` `模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Welcome to the official Google DeepMind repository for 4D Representations.
> L5: * Scaling 4D Representations focuses on evaluating self-supervised learning on non-semantic vision tasks that are mo
> L63: ## Checkpoints

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/representations4d 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 391 --> 446
    line [408, 395, 419, 422, 423, 424, 428, 429, 430, 431, 432, 434, 436, 437, 439, 442]
```

2026-11-02 408 → 2026-12-05 442（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `448ecbbb04df` · [字段定义](../../DATASET.md)*
