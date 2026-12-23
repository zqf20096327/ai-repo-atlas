# Lakonik/ComfyUI-piFlow

⭐ 602 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Lakonik/ComfyUI-piFlow) · [官网](https://github.com/Lakonik/LakonLab) · 个人维护

**为 ComfyUI 提供 pi-H3/AsymFlow/pi-Flow 少步生成模型节点**

面向 ComfyUI 的自定义节点集合，实现 pi-H3、AsymFlow、pi-Flow 三个模型家族：pi-H3 为 MiniMax H3 的快速版本（2–4 步采样、无需 VAE 解码器），AsymFlow 在像素空间生成写实图像，pi-Flow 支持少步快速生成。附带配套 Workflows 并随模型版本（pi-H3 1.5）更新。要求 ComfyUI 0.45.0 及以上，安装前需卸载非官方同类扩展。通过 git clone 到 custom_nodes 目录安装，代码采用 Apache-2.0 许可，工作流中模型受各自许可约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 pi-H3（2–4 步、无需 VAE 解码器）、AsymFlow、pi-Flow 三个模型家族
- 提供配套 ComfyUI Workflows 并随 pi-H3 1.5 更新
- AsymFlow 支持像素空间写实图像生成

## 适用场景

- 在 ComfyUI 中以少步采样快速生成图像
- 在像素空间生成写实图像
- 运行官方维护的 pi-H3/pi-Flow 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-piFlow** is a collection of custom nodes for ComfyUI that implement the following model families:
> L26: **This extension requires ComfyUI version 0.45.0 or higher**. Older ComfyUI releases are no longer supported.

## 星数曲线

```mermaid
xychart-beta
    title "Lakonik/ComfyUI-piFlow 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 318 --> 627
    line [343, 450, 477, 490, 502, 515, 522, 526, 531, 544, 557, 563, 569, 575, 577, 580, 582, 583, 585, 587, 593, 595, 597, 599, 602, 602]
```

2026-11-24 343 → 2026-12-23 602（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c420c053d21a` · [字段定义](../../DATASET.md)*
