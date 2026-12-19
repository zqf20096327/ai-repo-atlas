# KrintCoding/Translato

⭐ 24 · C# · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/KrintCoding/Translato) · [官网](https://github.com/KrintCoding/Translato/releases/latest) · 个人维护

**屏幕文字就地翻译覆盖工具，面向游戏与视频字幕用户**

Windows 桌面应用（WinUI 3，GPL-3.0-or-later）：按 F8 框选屏幕任意文字，通过本地 OCR 识别后在原位置绘制译文覆盖层，适用于游戏、视频字幕与应用界面；可固定区域随文本变化重复翻译，保留原排版样式。识别由内置 PaddleOCR 模型（经 RapidOcrNet 与 ONNX Runtime）或 Windows OCR 在本机完成，截图不保存不上传。翻译服务可选用默认免费的 MyMemory，也可配置 DeepL、Azure、Google、OpenAI、Claude、Gemini、OpenRouter 的 key，或用本机 Ollama / 自建 LibreTranslate、OpenAI 兼容服务器实现离线翻译。未签名安装包可能触发 SmartScreen 拦截，暂无 ARM64 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- F8 框选即译，译文按原排版绘制在原文字位置
- 内置 PaddleOCR 离线识别 25 种语言，截图不留存不发送
- 支持固定区域持续翻译变化的字幕与对话框
- 多翻译服务可配：MyMemory 免费默认，Ollama/自建服务器可全程离线

## 适用场景

- 把无中文的游戏对话或界面文字就地翻译成中文
- 看外语视频时固定字幕区域持续翻译
- 翻译外语应用或网页中的界面文本

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L28: Press F8 , drag a frame around the text and read the translation where the text was. Click anywhere to hide it. No 
> L34: Built-in PaddleOCR models read the text without an internet connection and without language packs. Only the recogni
> L37: MyMemory works for free with no sign-up. Add a key for DeepL, Microsoft, Google, OpenAI, Claude, Gemini or OpenRout

## 星数曲线

```mermaid
xychart-beta
    title "KrintCoding/Translato 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19"]
    y-axis "stars" 1 --> 26
    line [3, 7, 15, 17, 21, 23, 24, 24]
```

2026-11-30 3 → 2026-12-19 24（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6954eadda249` · [字段定义](../../DATASET.md)*
