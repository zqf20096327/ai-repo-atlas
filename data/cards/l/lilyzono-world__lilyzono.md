# lilyzono-world/lilyzono

⭐ 59 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lilyzono-world/lilyzono) · 个人维护

**开源 Windows 漫画翻译应用：语音或文字指令驱动的翻译工作台**

面向个人读者与译者的 Windows 桌面应用，包含三个模块：LilyDive 通过语音或文字指令操作翻译流程；Studio 提供漫画翻译流水线（打开 CBZ/PDF/PSD、检测气泡与文字并 OCR、抹除原文并重绘背景、翻译、排版、导出 PNG/PSD/PDF/CBZ）；Companion 在浏览器或阅读器窗口上叠加显示译文，无需导入页面。文本检测、OCR、抹除与内置翻译模型均在本地运行，模型下载后可离线使用，无需 NVIDIA 显卡；也支持 Google Translate、ChatGPT 登录或多家 API key 翻译。目标语言为越南语、英语等 8 种。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文字指令驱动操作，简单指令本地解析不依赖 AI 模型，复杂指令交由 ChatGPT、Ollama、LM Studio 等模型执行
- 本地流水线：气泡检测、OCR、文本抹除重绘、翻译、排版、批量处理与书架管理
- 多翻译后端：Google Translate、ChatGPT 账号登录、OpenAI/Gemini/DeepSeek 等 API key，以及 5 个本地翻译模型
- 内置语音识别（越南语/英语）本地运行，操作前有 Allow 确认机制

## 适用场景

- 把日/韩/中漫画翻译成越南语或英语等 8 种语言并导出
- 在浏览器或漫画阅读器里滚动阅读时实时显示译文
- 批量翻译整本章节并保留排版可手工微调
- 通过语音指令让应用代为执行翻译步骤

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Say “translate page 2”, and LilyDive does it. A free, open-source Windows app that translates manga, manhwa and man
> L20: - **Studio** removes the text, translates it and letters it again, for one page or a whole chapter.
> L23: The app finds, removes and letters text on your computer and sends no picture anywhere for it. Once the models are 

## 星数曲线

```mermaid
xychart-beta
    title "lilyzono-world/lilyzono 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 61
    line [30, 31, 32, 52, 55, 59]
```

2026-12-24 30 → 2027-01-01 59（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bcbf99219893` · [字段定义](../../DATASET.md)*
