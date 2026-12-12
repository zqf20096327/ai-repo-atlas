# nikiomori/Pretype

⭐ 60 · Swift · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nikiomori/Pretype) · [官网](https://pretype.app) · 个人维护

**macOS 全系统离线 AI 自动补全：每个文本框内给出建议**

运行于菜单栏的 macOS 应用，通过 Accessibility 权限读取焦点文本框并在光标处显示本地模型生成的建议，Tab 逐词接受、Shift-Tab 全部接受。功能覆盖拼写修正、选中文本改写、按屏幕对话生成回复草稿、按键听写（支持 Parakeet 转写）、表情与算术展开；8 种界面语言、按应用设置风格。默认全部在设备上运行，可选接入托管 API 提供商。需 macOS 26+ 与 Apple Silicon，8GB 内存可用，brew 或下载安装包安装。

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

- 本地模型生成建议，延迟 17–81 ms，文本默认不出设备
- 全系统覆盖：原生应用、Electron 应用与网页的文本框
- 拼写修正、改写、回复草稿、按键听写、语音转英译
- 托管模型可选 OpenAI、Anthropic、Gemini、Ollama 等后端

## 适用场景

- 在任意输入框获得无需联网的自动补全
- 写邮件/消息时按屏幕对话生成回复草稿
- 用按键听写并自动整理标点、专有名词

## 场景标签

`AI 写作` `语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **System-wide AI autocomplete for macOS.**
> L6: Pretype shows a suggestion at the caret in each text field. A local model makes it. Your text stays on your Mac, unl
> L75: |**Hosted models** *(optional, off)*|OpenAI, Anthropic, Google Gemini, Groq, Mistral, OpenRouter, DeepSeek, or a lo

## 星数曲线

```mermaid
xychart-beta
    title "nikiomori/Pretype 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 47 --> 61
    line [48, 50, 51, 52, 53, 55, 57, 58, 60, 60]
```

2026-11-13 48 → 2026-12-12 60（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4ee63261273f` · [字段定义](../../DATASET.md)*
