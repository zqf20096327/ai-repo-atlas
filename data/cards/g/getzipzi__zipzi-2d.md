# getzipzi/zipzi-2d

⭐ 322 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/getzipzi/zipzi-2d) · [官网](https://zipzi2d.com) · 个人维护 · 中文 README

**供 AI agent 与人协作编辑 2D 建模动画的开源桌面工具**

macOS 与 Windows 平台的开源 2D 建模与动画桌面编辑器，目前处于 Alpha 阶段，API 与项目格式可能变更。核心机制：编辑器与 Python/Rust SDK 操作同一打开的模型，共享一份撤销历史，因此编程 agent 可对模型做检查、重命名等可撤销编辑。功能覆盖网格、参数、变形器、BlendShapes 与骨骼装配，支持 PSD 导入、Live2D Cubism 运行时包导入导出、Spine JSON/二进制导入与 JSON 导出（支持程度因格式版本而异）。SDK 组件 MIT，编辑器组件 GPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编辑器与 Python/Rust SDK 共享撤销历史，人机可协同编辑同一模型
- 支持 PSD 导入与 Live2D Cubism 运行时包导入/导出
- Spine JSON/二进制导入与 JSON 导出
- 提供 pip 安装的 Python SDK 与本地 Runtime 两种工作流

## 适用场景

- 让编码 agent 检查并批量重命名打开模型中的网格
- 在开源编辑器中做 2D 骨骼动画与表情/物理预览
- 在 Live2D Cubism 与 Spine 等格式间交换资产

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Zipzi 2D is an open-source desktop editor for 2D modeling and animation on macOS and Windows. You and an AI agent ca
> L27: Try asking your coding agent to inspect the meshes in an open model and rename them in one undoable edit. Setup and

## 星数曲线

```mermaid
xychart-beta
    title "getzipzi/zipzi-2d 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 63 --> 345
    line [86, 101, 112, 125, 137, 161, 202, 219, 224, 233, 244, 248, 256, 261, 265, 267, 270, 276, 283, 284, 290, 296, 302, 312, 317, 322, 322]
```

2026-12-04 86 → 2027-01-02 322（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d280ae430b07` · [字段定义](../../DATASET.md)*
