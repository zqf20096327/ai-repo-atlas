# sambecker/exif-photo-blog

⭐ 1,728 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/sambecker/exif-photo-blog) · [官网](https://photos.sambecker.com) · 个人维护

**摄影师博客模板：每张照片展示 EXIF 参数并支持 AI 生成描述**

基于 Next.js 的照片博客模板，通过 Vercel 一键部署，需配置 Vercel Postgres 与 Vercel Blob 存储。核心功能包括照片上传时自动提取 EXIF（光圈/快门/ISO）、标签组织、无限滚动、OG 图自动生成、CMD-K 搜索、内置认证与 RSS/JSON 订阅。可选启用 AI 能力：配置 Vercel AI Gateway（推荐路径）或直连 OpenAI/OpenAI 兼容端点后，可自动生成照片的标题、说明、标签与语义字段，并支持基于颜色的排序。还可接 Google Places/Geocoding API 添加位置信息。支持 S3、Cloudflare R2、MinIO 等存储后端，附带本地脚本进行程序化上传。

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

- 照片上传时自动提取 EXIF 相机参数
- 可配置 Vercel AI Gateway 或 OpenAI 兼容端点生成照片描述/标签
- 支持 Vercel Blob、S3、Cloudflare R2、MinIO 存储后端
- 内置认证、CMD-K 搜索、OG 图自动生成与 RSS/JSON 订阅

## 适用场景

- 搭建展示拍摄参数的个人摄影博客
- 上传照片时自动生成标题与标签描述
- 将照片库托管到自有 S3/R2/MinIO 存储

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L27: - Photo upload with EXIF extraction
> L33: - AI-generated text descriptions
> L110: To enable AI-powered color analysis and text descriptions of photos, configure a provider. Vercel AI Gateway is th

## 星数曲线

```mermaid
xychart-beta
    title "sambecker/exif-photo-blog 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 1727 --> 1731
    line [1728, 1729, 1730, 1729, 1730, 1729, 1728, 1730, 1729, 1730, 1728, 1728]
```

2026-11-08 1,728 → 2026-12-08 1,728（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d93ae02752b2` · [字段定义](../../DATASET.md)*
