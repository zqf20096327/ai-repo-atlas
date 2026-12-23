# Unheat/Kites

⭐ 56 · TypeScript · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Unheat/Kites) · [官网](https://kites-translator.pages.dev/) · 个人维护

**浏览器内漫画翻译 Chrome 扩展：本地 WebGPU 全流程翻译**

一个 Chrome MV3 扩展，在浏览器内通过 WebGPU 本地运行 OCR、背景修复（inpainting）与排版，实现漫画/条漫的即时翻译，图像不上传云端。翻译引擎可选本地 WebLLM、Google Translate、共享云池或自定义 API（OpenAI/Claude/Gemini）。支持悬停即译、批量章节翻译、ZIP 导出，以及内置 Studio 编辑器修正译文与排版。安装方式包括 Chrome 商店一键安装、Release zip 手动加载和源码构建；无需 Python、终端或 CUDA 依赖。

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

- WebGPU 本地运行 OCR（PaddleOCR v3-v6）、inpainting 与排版，图像不出浏览器
- 翻译引擎可选：本地 WebLLM（Qwen/Gemma/Llama 3.2）、Google Translate、云共享池或自定义 API key
- 支持超长条漫（>14,000px）1D canvas 分块全分辨率翻译
- 内置 Studio 编辑器：气泡编辑、inpaint 笔刷、并排校对、原图分辨率导出

## 适用场景

- 在 Twitter/X、Pixiv、MangaDex 等网站悬停翻译漫画对话
- 整章批量翻译条漫并导出 ZIP 离线阅读
- 本地化漫画翻译后用 Studio 修正译文与排版

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L28: **Kites changes that.** It is a lightweight Chrome extension that runs state-of-the-art vision and language models 
> L130: |**Translation**|**WebLLM** *(Local WebGPU)* **Cloud Shared Pool** *(100/day free)* **Google Translate** *(Unlimit
> L140: The official and easiest way to install Kites. Includes automatic background updates and Google Web Store security

## 星数曲线

```mermaid
xychart-beta
    title "Unheat/Kites 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 42 --> 57
    line [43, 47, 48, 50, 52, 53, 54, 55, 56, 56]
```

2026-11-24 43 → 2026-12-23 56（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `56393c77bf29` · [字段定义](../../DATASET.md)*
