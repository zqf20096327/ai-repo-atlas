# zai-org/SCAIL-2

⭐ 1,367 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/zai-org/SCAIL-2) · 组织维护

**角色动画视频生成模型：参考图+驱动视频端到端生成**

SCAIL-2 是开源角色动画模型的官方推理与训练代码仓库（AAAI 2027）：以一张参考图和一段驱动视频为输入，直接生成受控角色动画视频，支持端到端动画模式、姿态驱动模式、角色替换、多参考输入与动物驱动。关键机制包括统一运动迁移接口（掩码通道+RoPE 设计）、Bias-Aware DPO LoRA、SAM3D-Body 网格渲染零样本控制；提供 ComfyUI 集成与 Relighting LoRA。权重托管于 Hugging Face/ModelScope，推理需 Python 3.10-3.12 并使用 SCAIL-Pose 子模块做输入预处理。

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

- 端到端角色动画：不依赖骨架等中间姿态表示
- 支持角色替换、多参考生成、动物驱动等场景
- 提供 ComfyUI 集成与 DPO/Relighting LoRA
- 发布训练代码（sat-scail2 分支）与 MotionPair-60K 数据集

## 适用场景

- 用一段驱动视频驱动参考图中的角色生成动画
- 将视频中的人物替换为指定角色形象
- 为动画/视频创作流水线生成姿态受控的角色视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L16: This repository contains the official implementation code of SCAIL-2: Unifying Controlled Character Animation with 
> L40: To bypass intermediate pose representation, we utilize several off-the-shelf models, including SCAIL-Preview, Wan-A
> L189: For animation mode, `--pose` can be an end-to-end driving video or a pose-rendered video, depending on how the sam

## 星数曲线

```mermaid
xychart-beta
    title "zai-org/SCAIL-2 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1337 --> 1369
    line [1339, 1340, 1341, 1343, 1344, 1345, 1350, 1353, 1354, 1356, 1359, 1360, 1362, 1363, 1365, 1366, 1367]
```

2026-11-29 1,339 → 2026-12-28 1,367（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7fb5372ccfa7` · [字段定义](../../DATASET.md)*
