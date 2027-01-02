# nao1215/rosier

⭐ 43 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nao1215/rosier) · [官网](https://rosierviewer.com/) · 个人维护

**跨平台大型图片/视频/漫画文件夹的快速查看器**

用 Rust 与 GPUI 构建的媒体查看器，读取本地文件夹而不移动、重命名或上传文件，支持 1-4 窗格同时浏览、漫画双页/长条阅读、视频 A-B 循环与多窗格同步播放。提供打字即筛的搜索、标签与收藏管理、可自由排布的看板、密码锁定与缩略图模糊的隐私模式，界面支持 11 种语言。通过各系统包管理器或 Releases 安装包分发。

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

- 最多 4 个窗格同时放映图片、视频或漫画
- 支持 CBZ/CBR/CB7/CBT/PDF 漫画与 RAW、HEIC、JPEG XL 等图片格式
- 可搜索 AI 生成图片的提示词、模型与 seed（AUTOMATIC1111/ComfyUI 等）
- 隐私模式：密码锁定、缩略图模糊、隐藏文件与文件夹名

## 适用场景

- 浏览数万张照片的大型图库并按文件名即时筛选
- 双页模式阅读漫画和电子书
- 前后对比照片并排放大到同一位置
- 本地整理带提示词元数据的 AI 生成图片

## 场景标签

 · 领域:媒体查看/桌面工具

## 证据(README 行号)

> L151: |Search|By file name as you type. A setting adds the prompts, models and seeds of AI-generated pictures (AUTOMATIC
> L19: A fast viewer for huge folders of pictures and videos. Watch up to four at once, or read a comic.

## 星数曲线

```mermaid
xychart-beta
    title "nao1215/rosier 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-12-30 41 → 2027-01-02 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d631ca97fc05` · [字段定义](../../DATASET.md)*
