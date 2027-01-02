# TreatTrick/KotobaSenpai

⭐ 15 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/TreatTrick/KotobaSenpai) · [官网](https://treattrick.github.io/KotobaSenpai/) · 个人维护 · 中文 README

**给日语视觉小说读者的 AI 伴读浮层：注音/声调/释义/翻译**

面向日语视觉小说玩家的 Windows 桌面浮层工具：通过屏幕 OCR 读取游戏文本，在原文上方直接渲染汉字注音与声调标记，并结合句子上下文用 AI 生成语境释义与整句翻译，目标语言不限列表（取决于所配置的 AI 模型）。本地词典随安装包内置，首次启动引导配置 AI provider 与选取游戏窗口；语境功能需用户自带 API key（BYOK），本地注音与词典查询可离线。基于 .NET 10 与 WPF 构建，提供安装包与源码构建两种获取方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在游戏画面原位渲染注音与声调，无需切换词典窗口
- 结合上下文消解同音异义词并重配声调（如 人気/生物/下手）
- 目标翻译语言无固定列表，由所配置 AI 模型支持的语言决定
- 提供安装包内置词典，并支持让本地编码 Agent 自动完成 provider 配置

## 适用场景

- 读日语 galgame 时直接在画面上看注音和声调
- 配置 AI 后获得贴合剧情的词义解释和整句翻译
- 用任何自己熟悉的语言阅读日语原文

## 场景标签

`OCR` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: An AI reading companion for Japanese visual novels. Furigana, pitch accents, contextual explanations, and sentence t
> L80: |**Setup & compatibility**|✅ **Simple, out-of-the-box**: bundles OCR and Japanese dictionaries with no hooking or h
> L116: KotobaSenpai is a Windows desktop app built with **.NET 10** and **WPF**. Its focused interface and in-window over

## 星数曲线

```mermaid
xychart-beta
    title "TreatTrick/KotobaSenpai 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 14, 15, 15]
```

2026-12-04 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `de3f00a3132f` · [字段定义](../../DATASET.md)*
