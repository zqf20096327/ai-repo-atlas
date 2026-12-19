# sambecker/exif-photo-blog

⭐ 1,733 · TypeScript · 推送 2026-12-14 · [GitHub](https://github.com/sambecker/exif-photo-blog) · [官网](https://photos.sambecker.com) · 个人维护

**摄影师自托管照片博客：展示照片并报告每张的 EXIF 参数**

基于 Next.js 的照片博客模板，部署到 Vercel（需 Vercel Postgres + Blob 存储，亦兼容 S3/R2/MinIO）。核心功能包括照片上传时的 EXIF 提取（光圈/快门/ISO）、标签组织、无限滚动、CMD-K 搜索、OG 图自动生成、RSS/JSON 订阅，以及 Fujifilm/OM SYSTEM 胶片模拟配方画廊。可选启用 AI 功能：调用视觉模型生成照片标题、标签、语义字段与色彩分析，支持 Vercel AI Gateway 或直接 OpenAI/OpenAI 兼容端点。管理端凭据登录上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 照片上传时自动提取并展示 EXIF 拍摄参数
- 可选 AI 生成标题/标签/语义描述与色彩分析（需视觉模型）
- 支持 Vercel AI Gateway 或 OpenAI 兼容端点两种接入路径
- 支持 Fujifilm/OM SYSTEM 配方与胶片模拟分类画廊

## 适用场景

- 搭建记录拍摄参数的个人摄影博客
- 用 AI 自动为上传照片补齐标题和标签
- 按镜头/相机/胶片配方组织照片集
- 对作品集隐藏 EXIF 数据仅作展示

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: # 📷 `EXIF` Photo Blog
> L27: - Photo upload with EXIF extraction
> L109: ### AI content generation

## 星数曲线

```mermaid
xychart-beta
    title "sambecker/exif-photo-blog 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1727 --> 1734
    line [1729, 1730, 1729, 1730, 1729, 1728, 1730, 1729, 1730, 1728, 1729, 1730, 1731, 1733, 1733]
```

2026-11-20 1,729 → 2026-12-19 1,733（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `ab16365f09cc` · [字段定义](../../DATASET.md)*
