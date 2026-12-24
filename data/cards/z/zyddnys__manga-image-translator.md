# zyddnys/manga-image-translator

⭐ 10,817 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/zyddnys/manga-image-translator) · [官网](https://cotrans.touhou.ai/) · 个人维护 · 中文 README

**一键翻译漫画等各类图片内文字的深度学习工具**

面向非专业翻译来源的图片（群聊图片、图板、漫画）提供文字检测、OCR、翻译、文字移除与重新排版的完整流水线。支持日语为主及简繁中文、英语等 20 余种语言，提供本地批处理、Web、API、WebSocket 四种运行模式，并维护在线 demo 与浏览器脚本版本。模型运行时自动下载；部分翻译服务需配置 API key。安装途径包括 pip/venv（Python 3.12+，部分依赖需 C++ 编译器）与 Docker（镜像约 15GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 检测→OCR→翻译→修复→排版的图片文字翻译流水线
- 支持本地批处理、Web、API、WebSocket 多种运行模式
- Docker 镜像内置全部依赖与模型，支持 GPU/CUDA 加速
- 官方在线 demo 站点与 Greasyfork 浏览器脚本

## 适用场景

- 批量翻译漫画图片或整个文件夹
- 搭建自己的图片翻译 Web/API 服务
- 给群聊和图板上看到的图片做即时翻译

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L9: > One-click translation of text in various images\
> L13: This project aims to translate images that are unlikely to be professionally translated, such as comics/images on v
> L15: Supports image repair (text removal) and typesetting.

## 星数曲线

```mermaid
xychart-beta
    title "zyddnys/manga-image-translator 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10618 --> 10835
    line [10636, 10643, 10652, 10678, 10687, 10698, 10702, 10708, 10714, 10719, 10728, 10734, 10742, 10751, 10759, 10761, 10767, 10772, 10774, 10787, 10791, 10796, 10800, 10804, 10810, 10817]
```

2026-11-25 10,636 → 2026-12-24 10,817（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `16ffe8400b3d` · [字段定义](../../DATASET.md)*
