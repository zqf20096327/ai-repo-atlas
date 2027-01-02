# Unheat/Kites

⭐ 57 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Unheat/Kites) · [官网](https://kites-translator.pages.dev/) · 个人维护 · 中文 README

**浏览器内本地 AI 漫画翻译 Chrome 扩展，边看边译**

Chrome MV3 扩展，通过 WebGPU 在用户本机显卡上运行 OCR、背景修复（inpainting）与排版模型，将网页上的漫画/条漫翻译为设定目标语言，图像不离开浏览器。提供悬浮徽章即时翻译、章节批量阅读器、离线 ZIP 导出，以及内置 Studio 编辑器用于修正译文、调整气泡与排版。翻译引擎可选本地 WebLLM、共享云池（每日 100 次免费）、Google Translate 或自定义 API key。安装途径为 Chrome Web Store、Release zip 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGPU 本地运行 OCR（PaddleOCR v3–v6）与 LaMa/AOT-GAN inpainting，图像不上传
- 翻译引擎可选：本地 WebLLM（Qwen/Gemma/Llama）或 Google Translate/自定义 API
- YOLO 与启发式气泡检测，自动适配字体颜色与气泡形状
- 内置 Studio：气泡内联编辑、修复画笔、原/净/排版对比导出

## 适用场景

- 在 Twitter/X、Pixiv、MangaDex 等网站上悬停翻译漫画对话
- 整章批量翻译长条漫并导出 ZIP 离线阅读
- 不希望图片上传云端、纯本地隐私翻译
- 用 Studio 修正机翻并调整排版做汉化

## 场景标签

`OCR` `目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L29: **Kites changes that.** It is a lightweight Chrome extension that runs state-of-the-art vision and language models 
> L131: |**Translation**|**WebLLM** *(Local WebGPU)* **Cloud Shared Pool** *(100/day free)* **Google Translate** *(Unlimit
> L133: |**OCR**|**PaddleOCR v3 – v6**|Industry-standard multilingual text detection and recognition with seamless 1D webt

## 星数曲线

```mermaid
xychart-beta
    title "Unheat/Kites 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 47 --> 58
    line [48, 50, 52, 53, 54, 55, 56, 57, 57]
```

2026-12-03 48 → 2027-01-02 57（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cb556093ae69` · [字段定义](../../DATASET.md)*
