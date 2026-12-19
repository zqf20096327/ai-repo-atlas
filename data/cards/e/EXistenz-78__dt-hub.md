# EXistenz-78/dt-hub

⭐ 25 · Swift · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/EXistenz-78/dt-hub) · 个人维护

**Draw Things 的 macOS 配套工作台，管理图像生成输入与提示词**

原生 macOS 应用，通过连接 Draw Things 的 gRPC 服务器组织图像生成流程：常驻的起始图像与 Moodboard 输入卡、经 Sidecar 在 iPad 上用 Apple Pencil 绘制修复遮罩的画布、本地 MLX LLM 生成与改进提示词，以及各带独立标签页的插件。结果窗口保留会话图像并在 PNG 内嵌完整配置，提供浏览全部项目图像的 Explore 网格与双图对比。独立社区项目，GPL-3.0，不隶属 Draw Things Technologies。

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

- 通过 Draw Things gRPC 服务器渲染，提供常驻可见的图像与 Moodboard 输入
- 画布窗口可经 Sidecar 在 iPad 上用 Apple Pencil 绘制修复遮罩
- 本地 MLX LLM 生成与改进提示词
- PNG 内嵌提示词、配置与耗时，Explore 网格可跨项目搜索元数据

## 适用场景

- 在 Mac 上用 Draw Things 生成图像时集中管理起始图、遮罩与 Moodboard
- 在 iPad 上手绘 inpainting 遮罩并回传到生成流程
- 用本地 LLM 辅助编写和改进提示词
- 按项目整理生成结果并跨项目搜索历史图像

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A native macOS companion for Draw Things: a dedicated workspace for **preparing and launching image generations**. D
> L5: This is an independent community project, not affiliated with or endorsed by Draw Things Technologies. It started as

## 星数曲线

```mermaid
xychart-beta
    title "EXistenz-78/dt-hub 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-19"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-20 21 → 2026-12-19 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d2b59409a231` · [字段定义](../../DATASET.md)*
