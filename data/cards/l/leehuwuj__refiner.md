# leehuwuj/refiner

⭐ 15 · Rust · MIT · 推送 2026-11-15 · [GitHub](https://github.com/leehuwuj/refiner) · 个人维护

**菜单栏 AI 文本翻译/润色工具，macOS/Windows 桌面应用**

运行在菜单栏/系统托盘的桌面应用，提供翻译、纠错与润色三种文本处理操作。通过全局快捷键（macOS ⌘E / Windows Ctrl+E）读取任意应用中选中的文本，在主窗口或光标旁的紧凑弹窗中处理；支持选择按钮图标触发。LLM 后端支持 Ollama（本地离线）、OpenAI 及 OpenAI 兼容服务器、Gemini、Groq，各模式可自定义 prompt。附带语言分析功能，可选记录输入并生成 CEFR 水平 HTML 报告。需 Rust 1.92+ 从源码构建；macOS 需辅助功能权限，Windows 依赖 UI Automation。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局快捷键读取任意应用选中文本并就地弹出处理结果
- 支持 Ollama 本地离线推理与 OpenAI/Gemini/Groq 后端
- 按模式自定义 prompt，支持语言变量占位符
- 可选语言分析报告（CEFR 估计、常见错误、学习计划）

## 适用场景

- 在任意应用中快捷翻译或润色选中的文本
- 无网络环境下用本地 Ollama 离线处理文本
- 记录自己的输入并让模型生成语言学习分析报告

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: A small AI-powered app for translating, correcting and refining text. It
> L10: - **Translate / Correct / Refine** in the main window, side by side.
> L18: - **Providers**: Ollama (local / offline), OpenAI and OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "leehuwuj/refiner 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3b5cf575deb0` · [字段定义](../../DATASET.md)*
