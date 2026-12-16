# zyddnys/manga-image-translator

⭐ 10,774 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/zyddnys/manga-image-translator) · [官网](https://cotrans.touhou.ai/) · 个人维护

**一键翻译漫画等各类图片内文字的工具**

面向非专业翻译的图像文字翻译流水线：检测文本区域、OCR 识别、翻译（支持日文为主，另含简繁中文、英文等 20 余种语言）、图像修复去字与排版渲染。提供本地批处理、Web 服务器、API、WebSocket 四种运行模式，模型在运行时自动下载到 ./models 目录。安装方式包括 pip/venv 与 Docker 镜像（约 15GB，含全部依赖与模型），另有编译二进制的 Rust 版本；部分翻译服务需提供 API key。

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

- 检测+OCR+翻译+图像修复（inpainting）+排版的完整流水线
- 支持本地批处理、Web、API、WebSocket 多种运行模式
- Docker 镜像内置全部依赖与模型，支持 CPU/GPU
- 可选翻译器/检测器/修复器多种实现，支持术语表加载

## 适用场景

- 批量翻译漫画图片并保留原版式
- 搭建在线图片翻译 Web 服务
- 通过 API 为其他应用提供图片翻译能力

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L9: > One-click translation of text in various images\
> L13: This project aims to translate images that are unlikely to be professionally translated, such as comics/images on v
> L15: Supports image repair (text removal) and typesetting.
> L202: $ python -m manga_translator local -v -i <path>

## 星数曲线

```mermaid
xychart-beta
    title "zyddnys/manga-image-translator 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 10597 --> 10790
    line [10613, 10615, 10619, 10624, 10625, 10627, 10633, 10636, 10643, 10652, 10678, 10687, 10698, 10702, 10708, 10714, 10719, 10728, 10734, 10742, 10751, 10759, 10761, 10767, 10772, 10774]
```

2026-11-17 10,613 → 2026-12-16 10,774（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `da16b9e28cbd` · [字段定义](../../DATASET.md)*
