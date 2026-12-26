# RedLnx-dev/redlnx

⭐ 92 · Rust · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/RedLnx-dev/redlnx) · [官网](https://redlnx.dev) · 个人维护

**本地优先的免费 RAW 照片工作站：管理、显影与编辑照片**

基于 Rust/Tauri 2/Svelte/wgpu 构建的桌面照片工作站，覆盖目录管理（去重、地理定位、人脸标签、时间线）、RAW 显影管线（Bayer/X-Trans 去马赛克、色彩分级、镜头校正）与导出（JPEG/WebP/AVIF/PNG/TIFF）。AI 能力以本地模型运行：基于描述的语义搜索、主体/天空/人物一键蒙版、AI 降噪、从既有 JPEG 提取风格，以及从用户历史修图学习的 ALTER-EGO 自动显影。支持从 Lightroom 迁移目录并同步 XMP，支持 738 种相机机型的 RAW 解码。全部处理在本机进行，无账号、无遥测、不上传数据。AGPL-3.0 许可，当前为 0.42.2 公测版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ALTER-EGO 从用户历史修图中学习风格并批量显影，数据不出本机
- 本地模型的语义搜索、一键蒙版（主体/人/天空/背景）与 AI 降噪
- 自有 RAW 管线：738 种相机解码、Bayer/X-Trans 去马赛克、wgpu GPU 渲染
- Lightroom 目录迁移与 XMP 调整同步，22 种语言

## 适用场景

- 在本机整理、筛选和归档大量活动照片并查重
- 不依赖云端服务完成 RAW 显影、降噪与风格化修图
- 从 Lightroom 迁移目录并保持 XMP 同步

## 场景标签

`语义搜索` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L9:  A complete workstation for your photos , free to use and free software.
> L188: - No account, no telemetry, no upload. Editing, style training and AI run on your hardware.
> L23:  License: AGPL-3.0

## 星数曲线

```mermaid
xychart-beta
    title "RedLnx-dev/redlnx 星数(近 13 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 99
    line [14, 51, 55, 59, 60, 64, 68, 69, 70, 71, 85, 91, 92]
```

2026-12-09 14 → 2026-12-26 92（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f9db23ccc418` · [字段定义](../../DATASET.md)*
