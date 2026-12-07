# everettjf/typetide

⭐ 40 · C++ · MIT · 推送 2026-11-13 · [GitHub](https://github.com/everettjf/typetide) · [官网](https://atomsprout.com/typetide/) · 个人维护 · 中文 README

**macOS/Windows 全局快捷键调用 AI 翻译与就地改写工具**

常驻菜单栏/系统托盘的工具，在任意应用中通过全局快捷键读取选中文本弹出翻译，或将输入框中的母语文本就地替换为目标语言译文。通过辅助功能 API 捕获选区并保留各应用原生撤销栈；后端可选 Apple Silicon 内置 MLX TranslateGemma、Windows 打包的 llama.cpp CPU 运行时、本地 Ollama 或 OpenAI 兼容 API，支持流式输出、模型自动选择与按应用排除列表。支持 11 种语言，需授予辅助功能权限（macOS）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局快捷键在任意应用内弹出翻译或就地替换文本
- 后端可插拔：内置离线模型 / Ollama / OpenAI 兼容 API
- 辅助功能 API 捕获选区，剪贴板回退并恢复原剪贴板
- 首次运行内置权限、后端与快捷键自检

## 适用场景

- 在邮件/聊天/IDE 中随时翻译外语文本
- 用母语打字后一键改写为目标语言再发送
- 离线或本地化场景下翻译敏感文本

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: TypeTide turns translation into an in-place system action. It lives in your menu bar (macOS) or system tray (Windows
> L27: - **Local or cloud** — pluggable backends: **Built-in TranslateGemma** (MLX on Apple Silicon Mac; bundled CPU runti

## 星数曲线

```mermaid
xychart-beta
    title "everettjf/typetide 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-28", "2026-11-29", "2026-12-07"]
    y-axis "stars" 29 --> 41
    line [30, 37, 38, 39, 40, 40]
```

2026-11-07 30 → 2026-12-07 40（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c741f8e77b5e` · [字段定义](../../DATASET.md)*
