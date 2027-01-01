# PrzemekSkw/imagemagick-webui

⭐ 142 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PrzemekSkw/imagemagick-webui) · 个人维护

**给 ImageMagick 提供 Web 图形界面并支持 AI 抠图与批处理**

基于 Next.js 前端与 FastAPI 后端的 ImageMagick Web 界面，通过 Docker Compose 一键部署，内置 PostgreSQL 与 Redis 队列。图像处理覆盖缩放裁剪、格式转换（WebP/AVIF/PDF 等）、滤镜、水印、旋转与批量处理；AI 功能包括基于 rembg 的一键背景移除、自动增强与 2x/4x 放大。提供实时预览、拖拽上传、终端模式（直接运行 ImageMagick 命令）、PWA 支持，安全侧有命令白名单、资源限制与非 root 容器。AI 仅是其中一项功能，去掉后仍是完整的图像处理界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 rembg 的一键 AI 背景移除与自动增强、LANCZOS 2x/4x 放大
- 批量处理与 12 类图像操作的 REST API（含 Swagger/ReDoc 文档）
- 终端模式直接执行 ImageMagick 原生命令
- Redis 队列、命令白名单、内存/超时/磁盘资源限制

## 适用场景

- 自托管一个网页版图像编辑与格式转换工具
- 批量给图片加水印、缩放或转 WebP/AVIF
- 一键移除照片背景

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: **A modern, beautiful web interface for ImageMagick with AI-powered features**
> L30: - **Background Removal** - One-click AI background removal using rembg
> L39: - **Terminal Mode** - Direct ImageMagick command input for power users

## 星数曲线

```mermaid
xychart-beta
    title "PrzemekSkw/imagemagick-webui 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 141 --> 144
    line [143, 142, 142]
```

2026-12-03 143 → 2027-01-01 142（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3f9e7297ccf3` · [字段定义](../../DATASET.md)*
