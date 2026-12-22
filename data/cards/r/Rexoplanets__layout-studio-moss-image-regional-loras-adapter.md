# Rexoplanets/layout-studio-moss-image-regional-loras-adapter

⭐ 6 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Rexoplanets/layout-studio-moss-image-regional-loras-adapter) · [官网](https://rexoplanets.github.io/layout-studio-moss-image/Layout_Studio_for_MOSS_Image.html) · 个人维护

**ComfyUI 适配节点：为 MOSS-Image 提供多角色 LoRA 区域绘制重绘**

面向 ComfyUI 的轻量适配节点与配套工作流，配合 The Layout Studio for MOSS-Image 节点使用。用户在拖拽画布上为最多 5 个角色绘制 bbox，工作流先以全局 JSON 提示词生成整图底稿，再用 SAM 3 按 bbox 生成分割掩码（经扩张与羽化），为每个角色区域套用专属角色 LoRA 逐一重绘，以减少概念混合/属性泄漏。依赖 ComfyUI、Layout Studio 节点、SAM 3 权重、MOSS-Image 模型及多个自定义节点；GPL v3 开源，社区独立工具，与 OpenMOSS 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布拖拽绘制最多 5 个角色 bbox 生成布局 JSON
- SAM 3 box-guided 分割 + 掩码扩张/羽化取代整矩形重绘
- 每个角色区域套用专属角色 LoRA 的分通道重绘工作流

## 适用场景

- 多角色图像生成时避免外观与服装细节互相串染
- 在可视化画布上精确指定每个角色在图中的位置
- 基于 MOSS-Image 的 ComfyUI 区域提示词工作流搭建

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Regional prompting with character LoRAs for MOSS-Image thanks to this lightweight adapter node for The Layout Studio
> L14: When combined with The Layout Studio for MOSS-Image ComfyUI node and the attached workflow, this lightweight ComfyU
> L34: 2. **Pass #1 — Global Scene Pass (`KSampler`):** Generates the full-scene base latent using the global JSON prompt,

## 星数曲线

```mermaid
xychart-beta
    title "Rexoplanets/layout-studio-moss-image-regional-loras-adapter 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-05 4 → 2026-12-22 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d11673b7fc7f` · [字段定义](../../DATASET.md)*
