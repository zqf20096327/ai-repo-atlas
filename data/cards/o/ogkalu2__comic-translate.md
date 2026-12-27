# ogkalu2/comic-translate

⭐ 3,050 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ogkalu2/comic-translate) · [官网](https://comictranslate.com) · 个人维护 · 中文 README

**自动翻译漫画/日漫/韩漫/条漫的桌面应用与浏览器扩展**

面向漫画读者与汉化者的自动翻译工具：检测气泡与文本、OCR 识别、擦除原文并渲染译文，支持 Images、PDF、EPUB、CBR、CBZ 等格式。覆盖 11 种源语言（英/韩/日/法/简繁中/俄/德/荷/西/意），译文方向可扩展。流水线由 RT-DETR-v2 气泡检测、多语种 OCR（manga-ocr/Pororo/PPOCRv5）、lama 类 inpainting 与 LLM 翻译（GPT-4.1/Claude/Gemini）组成；v2.0 引入 Manual Mode 供修正自动模式的错误。GPU 加速仅源码运行可用；CBR/RAR 解压需外部工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 气泡检测→OCR→inpainting→LLM 翻译→文字渲染的完整流水线
- 支持 Images/PDF/EPUB/CBR/CBZ 等多种格式与 11 种源语言
- Windows/macOS 桌面安装包与 Chromium 浏览器扩展两种形态
- Manual Mode 可修正检测/OCR/清理阶段的输出

## 适用场景

- 想直接阅读未翻译的日漫/韩漫/条漫
- 批量翻译整本 PDF 或 CBZ 漫画文件
- 自动模式出错时手动修正文本检测与 OCR 结果
- 在网页上通过浏览器扩展直接阅读外文漫画

## 场景标签

`OCR` `图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: This project was created to utilize the ability of State of the Art (SOTA) Large Language Models (LLMs) like GPT and
> L114: bubble-and-text-detector. RT-DETR-v2 model trained on 11k images of comics (Manga, Webtoons, Western).
> L136: Currently, this supports using GPT-4.1, Claude-4.5,

## 星数曲线

```mermaid
xychart-beta
    title "ogkalu2/comic-translate 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3022 --> 3052
    line [3024, 3025, 3028, 3030, 3029, 3030, 3032, 3033, 3032, 3031, 3033, 3032, 3034, 3038, 3040, 3042, 3044, 3047, 3048, 3050, 3050]
```

2026-11-28 3,024 → 2026-12-27 3,050（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bcb78ba44d87` · [字段定义](../../DATASET.md)*
