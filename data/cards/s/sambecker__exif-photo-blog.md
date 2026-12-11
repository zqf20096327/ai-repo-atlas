# sambecker/exif-photo-blog

⭐ 1,728 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/sambecker/exif-photo-blog) · [官网](https://photos.sambecker.com) · 个人维护

**摄影博客模板：每张图片展示 EXIF 参数并支持 AI 生成描述**

基于 Next.js 的摄影博客模板，通过 Vercel 一键部署，需要 Vercel Postgres 与 Vercel Blob 存储。上传照片时自动提取 EXIF 数据（光圈、快门、ISO），支持标签整理、无限滚动、明暗模式、OG 图自动生成、CMD-K 搜索与 RSS/JSON 订阅。可选启用 AI 功能：调用视觉模型为照片生成标题、标签与文字描述，支持 Vercel AI Gateway 或直接 OpenAI/OpenAI 兼容端点；另支持 Fujifilm、OM SYSTEM 等胶片模拟配方分类。本地开发需 Node.js 与 Vercel CLI。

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

- 照片上传时提取并展示 EXIF 相机参数
- AI 视觉模型自动生成标题、标签、文字描述（Vercel AI Gateway 或 OpenAI 兼容端点）
- 支持 S3、Cloudflare R2、MinIO 等多种对象存储的程序化上传
- Fujifilm 配方与胶片模拟分类展示

## 适用场景

- 搭建展示相机拍摄参数的个人摄影博客
- 上传照片后自动生成标题与标签减少手动整理
- 按镜头、机身、胶片模拟等维度组织照片库

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L27: - Photo upload with EXIF extraction
> L33: - AI-generated text descriptions
> L109: ### AI content generation
> L111: To enable AI-powered color analysis and text descriptions of photos, configure a provider. Vercel AI Gateway is th

## 星数曲线

```mermaid
xychart-beta
    title "sambecker/exif-photo-blog 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-11"]
    y-axis "stars" 1727 --> 1731
    line [1728, 1729, 1730, 1729, 1730, 1729, 1728, 1730, 1729, 1730, 1728, 1728]
```

2026-11-12 1,728 → 2026-12-11 1,728（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d2d2ceb320f4` · [字段定义](../../DATASET.md)*
