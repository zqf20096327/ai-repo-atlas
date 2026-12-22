# Lakonik/ComfyUI-piFlow

⭐ 602 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Lakonik/ComfyUI-piFlow) · [官网](https://github.com/Lakonik/LakonLab) · 个人维护

**为 ComfyUI 提供 pi-H3/AsymFlow/pi-Flow 少步图像生成节点**

ComfyUI 自定义节点集合，实现 pi-H3、AsymFlow、pi-Flow 三个模型家族：pi-H3 面向 MiniMax H3，2–4 步生成且无需 VAE 解码器；AsymFlow 在像素空间生成写实图像；pi-Flow 提供少步快速生成。配套提供工作流文件，要求 ComfyUI 0.45.0 以上版本，安装前需卸载非官方的同类扩展以免冲突，通过 git clone 到 custom_nodes 目录安装，代码采用 Apache-2.0 许可。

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

- 实现 pi-H3、AsymFlow、pi-Flow 三个模型家族的 ComfyUI 节点
- pi-H3 支持 2–4 步生成且无需 VAE 解码器
- 提供配套工作流文件并持续更新

## 适用场景

- 在 ComfyUI 中用 pi-H3 少步生成图像
- 在像素空间生成写实图像
- 使用 pi-Flow 进行少步快速图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **ComfyUI-piFlow** is a collection of custom nodes for ComfyUI that implement the following model families:
> L26: **This extension requires ComfyUI version 0.45.0 or higher**. Older ComfyUI releases are no longer supported.
> L30: Clone this repo into your ComfyUI `custom_nodes` directory.

## 星数曲线

```mermaid
xychart-beta
    title "Lakonik/ComfyUI-piFlow 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 318 --> 627
    line [343, 450, 477, 490, 502, 515, 522, 526, 531, 544, 557, 563, 569, 575, 577, 580, 582, 583, 585, 587, 593, 595, 597, 599, 602]
```

2026-11-23 343 → 2026-12-22 602（+259）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bf62b0672d3a` · [字段定义](../../DATASET.md)*
