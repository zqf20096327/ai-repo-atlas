# mekedron/ClipSlop

⭐ 43 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mekedron/ClipSlop) · [官网](https://mekedron.github.io/ClipSlop/) · 个人维护

**给 macOS 用户的快捷键 AI 文本处理工具：语法修正/翻译/改写**

ClipSlop 是一款免费开源的 macOS 文本转换工具，在任意应用内通过全局快捷键对选中文本运行 AI 提示词：语法修正、翻译（18 种语言）、改写（7 种语气）、格式化为邮件或 Markdown 等。支持将多个提示词串联为转换管线，每步保存为历史节点，可回溯与分支；提供屏幕 OCR（基于 Apple Vision 本地识别）、`//` 内联自定义指令、导入导出 JSON、iCloud 同步。后端可接 ChatGPT 登录、OpenAI API、Anthropic、Ollama 及 OpenAI 兼容服务。提供免编译的下载版本，附带 17 种语言界面。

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

- 全局快捷键 Inline Run：选中即转换并就地粘贴结果
- 提示词串联管线，历史步骤可导航与分支
- 屏幕 OCR（Apple Vision 本地识别）可继续串联翻译/摘要
- Settings Assistant 通过工具调用管理提示词库与引擎配置

## 适用场景

- 写邮件时一键修语法、翻译或改成商务语气
- 对 PDF/图片中的文字做 OCR 后继续翻译与摘要
- 把多步改写流程串成可回溯的转换管线

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6:  AI-powered text transformations for macOS — fix grammar, translate, rewrite, format — without leaving your app.
> L11: ClipSlop is a free, open-source AI writing tool for macOS that works in any app. Fix grammar, translate text, rewri
> L114: - **Inline Run** — Assign a global hotkey to any prompt. Captures selected text, runs the prompt, pastes the resul

## 星数曲线

```mermaid
xychart-beta
    title "mekedron/ClipSlop 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-15", "2026-12-24", "2026-12-26"]
    y-axis "stars" 38 --> 44
    line [39, 41, 42, 43, 43]
```

2026-11-27 39 → 2026-12-26 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f78f994820b` · [字段定义](../../DATASET.md)*
