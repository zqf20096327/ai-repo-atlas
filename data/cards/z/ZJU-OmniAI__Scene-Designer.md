# ZJU-OmniAI/Scene-Designer

⭐ 30 · Python · 推送 2026-12-08 · [GitHub](https://github.com/ZJU-OmniAI/Scene-Designer) · [官网](https://zju-omniai.github.io/Scene-Designer/) · 组织维护 · 中文 README

**面向研究者的 agentic 3D 场景生成模型训练与推理框架**

浙江大学团队的研究项目，训练具备场景设计与场景质量评判能力的模型：先以 Scene-OTA-35K 与 Scene-OTC-15K 经验数据进行联合监督微调得到 Scene-Builder，再通过 Scene-GRPO 强化学习（分支排序与改进两类局部奖励，冻结 Critic 评估）优化家具构建。发布 SFT 阶段模型权重与 Scene-OTC-Bench 评测集，依赖外部 SceneSmith 工具服务执行场景操作，策略每阶段读取五个视角图像。要求 Linux 与 Python 3.11，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Scene-OTA-35K 与 Scene-OTC-15K 两类经验数据集构建管线
- Scene-GRPO 强化学习：分支排序奖励与改进奖励
- 发布 Scene-Builder-Qwen3-VL-8B-Instruct SFT 权重与 Scene-OTC-Bench 评测集
- 推理时通过 SceneSmith 工具服务器执行场景工具并获取五视角观测

## 适用场景

- 生成布局连贯、物理有效的 3D 室内场景（地板、家具、墙面、天花板）
- 复现 Scene-OTA/Scene-OTC 数据构建与 SFT、GRPO 训练流程
- 用 Scene-OTC-Bench 评测场景设计与评判能力

## 场景标签

`模型评测` `多模态` `微调` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L33: **Scene-Designer** learns **design intelligence**: the ability to both **design a scene** and **critique its qualit
> L50: Joint supervised fine-tuning develops scene construction and critique capabilities, producing **Scene-Builder**. **
> L63: |**Scene-Builder-Qwen3-VL-8B-Instruct**|Full SFT checkpoint, initialized from Qwen3-VL-8B-Instruct|🤗 Model|

## 星数曲线

```mermaid
xychart-beta
    title "ZJU-OmniAI/Scene-Designer 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-12-02 27 → 2027-01-01 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `09e58a0b28c8` · [字段定义](../../DATASET.md)*
