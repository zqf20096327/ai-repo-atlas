# ralksta/ComfyUI-Photoshoot

⭐ 305 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ralksta/ComfyUI-Photoshoot) · 个人维护

**ComfyUI 节点集：一次构建人物，批量生成保持角色一致的提示词系列**

一组 ComfyUI 自定义节点（22 个），把人物构建（38 个字段）与拍摄指导分离，生成结构化英文提示词、像素尺寸与确定性种子，沿 10 个轴（构图、视角、姿态、表情、光照、场景、服装、画幅、焦点、噪声）变化而人物保持一致。采用确定性 Kronecker 种子序列与随构图缩短描述的机制保持长序列连贯。无 ComfyUI 之外的运行时依赖，最终画面取决于用户所选 checkpoint 与采样器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 轴系列规划（7 种构图、24 姿态、94 表情、30 光照等），带确定性 Kronecker 种子序列
- Studio 侧边栏 All-in-One 模式与 5 个预置工作流（11–30 节点）
- Lightbox 选片与 Finish favourites 仅重渲保留图
- 8 个一键 Starter Packs 与 Save Dataset LoRA 训练导出（NNNN.png + NNNN.txt）

## 适用场景

- 为同一角色批量生成多构图、多姿态的图像系列
- 生成多视角图片数据集用于 LoRA 训练
- 用 Studio 侧边栏按轴微调拍摄方案后出片

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Build a person once. Now shoot 40 photos of her.** Photoshoot generates structured natural-language prompt series
> L33: > **Text nodes by design:** Every builder and Series node emits English prompt strings, pixel dimensions, and deter

## 星数曲线

```mermaid
xychart-beta
    title "ralksta/ComfyUI-Photoshoot 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 143 --> 319
    line [157, 158, 174, 217, 227, 235, 241, 245, 247, 252, 253, 257, 259, 260, 265, 270, 273, 278, 284, 287, 291, 294, 300, 304, 305]
```

2026-11-13 157 → 2026-12-12 305（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9c6ccdfe08d4` · [字段定义](../../DATASET.md)*
