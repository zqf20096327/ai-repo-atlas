# RedLnx-dev/redlnx

⭐ 69 · Rust · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/RedLnx-dev/redlnx) · [官网](https://redlnx.dev) · 个人维护

**本地优先的照片工作站：管理、RAW 显影与 AI 辅助修图**

用 Rust/Tauri/Svelte 编写的开源照片工作站，覆盖目录管理、重复检测、地图定位、RAW 显影管线、批选与导出（JPEG/WebP/AVIF/PNG/TIFF）。AI 功能以本地模型运行：一键主体/人物/天空/背景蒙版、AI 降噪（GPU 加速）、语义搜索照片、Cull Assist 提议淘汰片，以及 ALTER-EGO 从用户既往修图学习个人风格并批量套用。无账户、无遥测，AI 与风格训练均在本机运行；需从源码构建，签名安装包尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- ALTER-EGO 在本地从用户修图记录学习并自动套用风格
- 本地模型生成主体/人物/天空/背景蒙版与 AI 降噪
- 738 个相机型号的 RAW 解码，支持 Lightroom 目录迁移与同步
- wgpu GPU 渲染（DirectX 12/Vulkan/Metal），无 GPU 时走 CPU 路径

## 适用场景

- 在本地电脑上管理和显影 RAW 照片而不上云
- 婚礼等活动照片的快速批选与风格化批量修图
- 从 Lightroom 迁移目录并保持同步

## 场景标签

`语义搜索` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L9:  A complete workstation for your photos , free to use and free software.
> L116: A RAW pipeline of its own, with Tone Curve, Color Mixer, Color Grading, Detail, Lens, Geometry, Effects, Calibrati
> L147: In a few minutes RedLnx learns from your edits, understands how you post-produce and, with a few clicks, does the 
> L188: - No account, no telemetry, no upload. Editing, style training and AI run on your hardware.

## 星数曲线

```mermaid
xychart-beta
    title "RedLnx-dev/redlnx 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 73
    line [14, 51, 55, 59, 60, 64, 68, 68]
```

2026-12-09 14 → 2026-12-17 68（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8f1efcf3e8e2` · [字段定义](../../DATASET.md)*
