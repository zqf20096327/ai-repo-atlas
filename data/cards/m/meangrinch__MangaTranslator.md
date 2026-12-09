# meangrinch/MangaTranslator

⭐ 388 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/meangrinch/MangaTranslator) · 个人维护 · 中文 README

**一键翻译漫画/韩漫/国漫页面的 AI 应用**

以 ML 模型驱动的漫画翻译应用：检测气泡、分格与气泡外文字，用扩散 inpainting 抹除原文并还原背景，再经 OCR+LLM 翻译并排版到 60+ 种语言。提供 Gradio Web UI 与 CLI 两种入口，支持单图、文件夹与 ZIP/CBZ 批量处理。翻译可接云端 API 或本地 OpenAI 兼容端点；Windows 下载便携包即用，Linux/macOS 需 Python 3.11+ 与 Git，源码安装需手动装 torch。另提供 Cleaning-only 模式仅去字不翻译，供人工 scanlation 流程使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 气泡/分格/气泡外文字检测（RF-DETR-Seg、RT-DETR-v2、SAM 2.1/3）
- 多种 inpainting 模型抹除原文并还原背景（含 LaMa、OpenCV）
- OCR+LLM 翻译支持 60+ 语言，可接云端 API 或本地 LLM
- ZIP/CBZ 批量处理与自定义字体排版

## 适用场景

- 一键翻译日文漫画页面供个人阅读
- 批量处理漫画文件夹或 CBZ 压缩包
- 仅清除文字为人工 scanlation 留出排版空间

## 场景标签

`图像视频处理` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: One-click app that translates manga, manhwa, manhua, and comics using ML models. Targets both speech bubbles and out
> L62: - **Translation**: OCR and translation supporting 60+ languages (cloud API or local LLM)

## 星数曲线

```mermaid
xychart-beta
    title "meangrinch/MangaTranslator 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09"]
    y-axis "stars" 364 --> 390
    line [366, 369, 371, 372, 373, 375, 376, 377, 379, 380, 383, 384, 386, 387, 386, 387, 388]
```

2026-11-10 366 → 2026-12-09 388（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `830f0d952add` · [字段定义](../../DATASET.md)*
