# meangrinch/MangaTranslator

⭐ 386 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/meangrinch/MangaTranslator) · 个人维护

**一键翻译漫画/韩漫/国漫图像的桌面应用**

基于 ML 模型的漫画翻译应用：检测对话框内与框外文字（YOLO、SAM），用扩散模型修复（Fibo、FLUX 系列、LaMa、OpenCV）擦除原文，经 OCR 与 LLM 翻译成 60+ 种语言，并以自定义字体完成排版渲染；支持单图、文件夹与 ZIP/CBZ 批量处理及图像放大。提供 Web UI（Gradio）与 CLI 两种使用方式，支持 Cleaning-only 模式仅去除文字不翻译。Windows 提供免依赖便携包，Linux/macOS 需 Python 3.11+ 与 Git，亦可从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话框与框外文字检测（YOLO、SAM 2.1/3）
- 多种图像修复模型擦除原文并还原背景
- OCR+LLM 翻译支持 60+ 种语言，可接云 API 或本地 LLM
- Web UI 与 CLI 双接口，ZIP/CBZ 批量处理

## 适用场景

- 把日文漫画一键翻译成中文等目标语言
- 人工扫翻前先批量清除原图文字
- 批量处理整部 ZIP/CBZ 漫画存档并保留目录结构

## 场景标签

`图像视频处理` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L9: One-click app that translates manga, manhwa, manhua, and comics using ML models. Targets both speech bubbles and out
> L61: - **Detection**: Speech bubble and outside-bubble text detection (YOLO, SAM 2.1/3)
> L63: - **Translation**: OCR and translation supporting 60+ languages (cloud API or local LLM)

## 星数曲线

```mermaid
xychart-beta
    title "meangrinch/MangaTranslator 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 354 --> 390
    line [363, 357, 364, 366, 369, 371, 372, 373, 375, 376, 377, 379, 380, 383, 384, 386, 387, 386, 386]
```

2026-11-02 363 → 2026-12-05 386（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `a464932ea739` · [字段定义](../../DATASET.md)*
