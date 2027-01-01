# nao1215/rosier

⭐ 43 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nao1215/rosier) · [官网](https://rosierviewer.com/) · 个人维护 · 中文 README

**面向消费者的海量图片/视频/漫画四窗格查看器**

用 Rust（GPUI）编写的媒体查看器，读取本地文件夹中的图片、视频与漫画，不移动、重命名或上传文件，支持 1-4 个窗格同时浏览、画中画、对比查看。图片支持 JPEG/PNG/WebP/HEIC/RAW 等，漫画支持 CBZ/CBR/CB7/PDF 等双页或长条阅读，视频支持 A-B 循环与多窗格播放。提供库搜索（可索引 AI 生成图的 prompt/model/seed）、标签、隐私锁定与模糊缩略图。跨 Linux/Windows/macOS，11 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最多四个窗格同时浏览图片、视频或漫画，支持画中画与照片定点对比
- 漫画以双页或单列长条方式阅读，支持 CBZ/CBR/CB7/CBT/PDF/EPUB
- 搜索可索引 AUTOMATIC1111、ComfyUI、NovelAI 等 AI 生成图的 prompt、模型与 seed
- 隐私功能：密码锁定、缩略图模糊、隐藏文件与文件夹名

## 适用场景

- 浏览上万张照片的大文件夹并按文件名即时搜索
- 以双页方式阅读本地漫画与漫画包
- 同时打开多个幻灯片窗格或对比编辑前后的照片
- 查看 AI 生成图及其 prompt、模型、seed 信息

## 场景标签

 · 领域:桌面工具/媒体查看

## 证据(README 行号)

> L18: A fast viewer for huge folders of pictures and videos. Watch up to four at once, or read a comic.
> L150: |Search|By file name as you type. A setting adds the prompts, models and seeds of AI-generated pictures (AUTOMATIC
> L176: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "nao1215/rosier 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43]
```

2026-12-30 41 → 2027-01-01 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `eb8b926a9e07` · [字段定义](../../DATASET.md)*
