# KrintCoding/Translato

⭐ 26 · C# · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/KrintCoding/Translato) · [官网](https://github.com/KrintCoding/Translato/releases/latest) · 个人维护

**屏幕文字实时识别与覆盖翻译的 Windows 桌面工具**

面向游戏玩家、视频观众与多语言文档使用者的屏幕翻译工具：F8 框选屏幕文字后本地 OCR 识别，翻译结果以透明窗口绘制在原文位置；Shift+F8 可钉住字幕区域，新字幕行出现即替换为译文。内置 PaddleOCR 模型（ONNX）离线识别 25 种语言，另有 Windows OCR 引擎作为补充；翻译服务默认 MyMemory 免费可用，可选 DeepL、Azure、Google、OpenAI、Claude、Gemini、OpenRouter、LibreTranslate、Ollama 或自定义服务器。截图不保存不外发，无遥测。Windows 安装器或便携版分发，安装版支持自动更新。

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

- 本地 PaddleOCR 离线识别 25 种语言，无需语言包
- 译文按原文布局绘制（列、菜单、表格保持分隔），支持字幕替换模式
- 多种翻译服务可选，含 Ollama 本机翻译路径
- 截图仅存内存、无遥测，API 密钥存于 Windows Credential Manager

## 适用场景

- 玩游戏时把外语对话和 UI 翻译成中文
- 看视频或直播时钉住字幕行自动替换译文
- 阅读漫画、文档里的外语文字

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Translate text anywhere on your screen and read it in place.**
> L31: Built-in PaddleOCR models read the text without an internet connection and without language packs. Only the recogni
> L95: Translato copies the selected area into memory, recognizes the text on your PC, groups it into paragraphs, columns 

## 星数曲线

```mermaid
xychart-beta
    title "KrintCoding/Translato 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1 --> 28
    line [3, 7, 15, 17, 21, 23, 24, 25, 26, 26]
```

2026-12-04 3 → 2027-01-02 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `43b5bab5e065` · [字段定义](../../DATASET.md)*
