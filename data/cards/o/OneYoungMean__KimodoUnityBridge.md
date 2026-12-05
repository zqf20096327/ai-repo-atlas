# OneYoungMean/KimodoUnityBridge

⭐ 118 · C# · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/OneYoungMean/KimodoUnityBridge) · 个人维护 · 中文 README

**为 Unity 项目添加本地 AI 生成角色动画的工具**

基于 NVIDIA Kimodo 的 Unity 插件，为已有 Unity 项目接入本地人形动画生成，支持提示词驱动动作、姿态与末端执行器约束、动作分析、烘焙、重定向、Animator 内容、Timeline 编辑与运行时播放。本地运行时随项目部署，生成与资产保留在 Unity 工作流内。要求 Unity 2022.3+、至少 8 GB 内存与模型所需磁盘空间；CUDA 为主要加速路径，提供 CPU 回退。通过 Unity Package Manager 的 git URL 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词驱动的人形动作生成，支持姿态与末端执行器约束
- 本地 QuickServer 运行时随项目部署，CUDA 加速为主、CPU 回退可用
- 集成 FlowHMR 视频转动捕与 UniMate 骨架渲染组件
- 提供 SKILL.md 的 AI Agent 使用手册与异步命令接口

## 适用场景

- 在 Unity 项目中通过输入提示词生成角色动作
- 从视频提取动作捕捉数据用于角色动画
- 在 Timeline 中编辑并烘焙生成的动画内容

## 场景标签

 · 领域:游戏开发/动画

## 证据(README 行号)

> L5: Kimodo adds local AI humanoid animation generation to an existing Unity project. It supports prompt-driven motion, p
> L8: - Supports Windows, macOS, and Linux; CUDA is the primary acceleration path and CPU fallback is available.

## 星数曲线

```mermaid
xychart-beta
    title "OneYoungMean/KimodoUnityBridge 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-12-03", "2026-12-05"]
    y-axis "stars" 109 --> 119
    line [113, 110, 114, 115, 116, 118, 118]
```

2026-11-02 113 → 2026-12-05 118（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bbdbecb87a6b` · [字段定义](../../DATASET.md)*
