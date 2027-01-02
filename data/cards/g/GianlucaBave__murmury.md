# GianlucaBave/murmury

⭐ 48 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/GianlucaBave/murmury) · [官网](https://murmury.pages.dev) · 个人维护

**开源通话 AI 助手：实时从你的文档生成带出处的答案，且屏幕共享不可见**

面向 Mac 与 Windows 的通话伴随工具：通过 ScreenCaptureKit 在本地读取通话对方音频，用 Whisper 本地转录，将问题文本连同用户文档发给自选的模型（云端 API、Ollama/LM Studio 本地模型或 OpenAI 兼容服务器），在通话进行中流式返回带出处（页码/单元格/时间点）的答案。答案窗口通过 NSWindowSharingNone 从屏幕共享与截图中排除（README 提供 0 像素验证脚本）。不加入会议机器人、不保存转录。自称 Cluely 的开源替代品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通话音频本地转录（Whisper），仅问题文本与文档出机
- 答案逐条标注来源，文档未覆盖时明说而非猜测
- 窗口从 ScreenCaptureKit/screencapture/CGWindowListCreateImage 捕获中排除
- 支持 Claude/OpenAI/Gemini/Grok/Groq/Mistral/OpenRouter 密钥或 Ollama/LM Studio 本地模型

## 适用场景

- 投资人通话前把商业计划书加载进去，实时回答对方财务问题
- 客户演示时按产品规格文档即时应答
- 合同谈判中快速核对条款内容

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L38: **A harness, not another AI.** Murmury is an audio harness for calls: it takes the call's audio, transcribes
> L42: **Your AI, your choice.** Use your own key for Claude, OpenAI, Gemini, Grok (xAI), Groq, Mistral or
> L52:  Applications. Needs a Mac with Apple Silicon (M1 or newer) and macOS 13 or later.

## 星数曲线

```mermaid
xychart-beta
    title "GianlucaBave/murmury 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 32 --> 48
    line [33, 34, 36, 37, 39, 42, 44, 45, 46, 47, 47]
```

2026-12-04 33 → 2027-01-02 47（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ed087e79ee68` · [字段定义](../../DATASET.md)*
