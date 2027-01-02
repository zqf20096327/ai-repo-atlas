# 1113800942/ComfyUI-H3MD-Character-Sheet-Designer

⭐ 23 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/1113800942/ComfyUI-H3MD-Character-Sheet-Designer) · [官网](https://huggingface.co/yj0942/H3MD-Character-Sheet-Designer) · 个人维护 · 中文 README

**ComfyUI 一键面板：用 Qwen Image 2.1 生成角色三视图/表情/特写参考表**

以 ComfyUI 自定义节点形式提供的角色参考图（character sheet）生成面板：提供 8 种版式（Single portrait、Hero + 4、Head 2×2、Full body 2×2、Turnaround、Expressions 2×3、Closeups 2×2 等），从一张全身基准图出发派生其余视图，并基于 DWPose 骨架裁切保证各格人物高度一致；内置姿势库与初始服装库，表情可经 LivePortrait 面部引擎套用并带 17 个微调滑杆；支持单格重绘、1440p 结果放大到 4K、H3 RefMod 导出。不包含 Qwen Image 2.1 权重，需按 Setup 页补齐模型与节点包。首次发布版本（0.1.0），README 列明若干已知缺陷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 8 种版式一键生成，所有视图派生自同一全身基准图以保持服装/背景一致
- 基于 DWPose 骨架测量裁切半身与表情格，配合 VOSR2 放大小尺寸裁切
- 表情套用走 LivePortrait 面部引擎，17 个微调滑杆
- 每次运行保存单元格、设置与发送给模型的完整报告

## 适用场景

- 为角色设计流程生成 turnaround 与多视角参考表
- 给同一角色生成不同表情与特写图
- 将成图导出为 H3 RefMod 供 MiniMax H3 / H3MD Director 使用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Character reference sheets with **Qwen Image 2.1**, made in one point-and-click panel inside ComfyUI: pick a layout,
> L29: - **Eight layouts**: Single portrait, Hero + 4, Head 2×2, Full body 2×2, Turnaround, Expressions 2×3, Closeups 2×2,

## 星数曲线

```mermaid
xychart-beta
    title "1113800942/ComfyUI-H3MD-Character-Sheet-Designer 星数(近 10 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 22
    line [11, 13, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-12-09 11 → 2027-01-02 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `023168cde0df` · [字段定义](../../DATASET.md)*
