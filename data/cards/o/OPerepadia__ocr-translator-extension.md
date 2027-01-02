# OPerepadia/ocr-translator-extension

⭐ 12 · TypeScript · MPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OPerepadia/ocr-translator-extension) · 个人维护

**浏览器扩展：本地 OCR 识别网页/图片文字并即时翻译**

Firefox 与 Chrome 浏览器扩展，可在网页上框选任意区域、右键图片或滚动时自动识别图像中的文字，并支持实时识别硬编码视频字幕。OCR 在浏览器本地运行，内置 PaddleOCR 系列模型（PP-OCRv6 多语言模型支持 50 种语言，另有西里尔文、韩文、阿拉伯文、天城文及漫画微调模型），并用本地版面模型将识别行分组为对话气泡。翻译默认走 Google Translate，可选 DeepL（自带 API key）或任意 OpenAI 兼容 LLM 端点。提供覆盖视图、面板视图、文本编辑与朗读功能。安装走 Firefox Add-ons 与 Chrome Web Store，开发用 WXT + TypeScript 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 PaddleOCR 识别，含漫画微调模型与脚本自动检测分类器
- 支持框选、右键、滚动自动翻译及实时视频字幕翻译
- 翻译后端可选 Google Translate、DeepL 或任意 OpenAI 兼容 LLM 端点
- 本地版面模型将识别行分组为气泡/自由文本区域

## 适用场景

- 阅读日文漫画时框选气泡查看翻译
- 观看内嵌外语字幕的视频时实时翻译字幕区域
- 识别网页图片或扫描件中的文字并复制或朗读

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L7: Browser extension that uses local OCR to extract text from images, comics, scans, or any area of a web page, and sho
> L26: - Run OCR locally in your browser with bundled PaddleOCR models.
> L32:  - Any OpenAI-compatible LLM endpoint, such as llama.cpp or Ollama. See LLM setup.

## 星数曲线

```mermaid
xychart-beta
    title "OPerepadia/ocr-translator-extension 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-20 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6bf0e471b182` · [字段定义](../../DATASET.md)*
