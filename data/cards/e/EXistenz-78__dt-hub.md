# EXistenz-78/dt-hub

⭐ 26 · Swift · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/EXistenz-78/dt-hub) · 个人维护

**Draw Things 的 macOS 伴侣应用：准备与启动图像生成**

原生 macOS 应用，连接 Draw Things 的 gRPC 服务器进行渲染，自身负责渲染之外的环节：常驻可见的起始图与 Moodboard 输入、可通过 Sidecar 在 iPad 上用 Apple Pencil 绘制 inpainting 蒙版的画布、本地 MLX LLM 生成与改进提示词、按标签页扩展的插件。功能还覆盖结果管理（元数据搜索、对比、32-bit float TIFF）、模型与 LoRA 管理、预设流水线及 Kandinsky SR、SeedVR2、Ming-Image 等模型集成。独立社区项目，GPL-3.0，非 Draw Things 官方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 gRPC 连接 Draw Things 服务器渲染，iPad Sidecar 画布绘制蒙版
- 本地 MLX LLM 生成与改进提示词
- Moodboard、项目系统与带完整元数据的 PNG 结果管理
- 集成 Kandinsky SR、SeedVR2、Ming-Image 等模型与 LoRA 管理

## 适用场景

- 在 Mac 上配合 Draw Things 做图像生成的前期准备与启动
- 用 iPad 手绘 inpainting 蒙版或直接在图上作画
- 集中管理生成结果、模型、LoRA 与预设

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A native macOS companion for Draw Things: a dedicated workspace for **preparing and launching image generations**. D
> L5: This is an independent community project, not affiliated with or endorsed by Draw Things Technologies. It started as
> L11: - **Canvas on your iPad.** The Canvas card opens in a window of its own that shows nothing but the drawing, as larg

## 星数曲线

```mermaid
xychart-beta
    title "EXistenz-78/dt-hub 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-20", "2026-12-21"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 25, 26, 26]
```

2026-11-22 21 → 2026-12-21 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e6a66276a18c` · [字段定义](../../DATASET.md)*
