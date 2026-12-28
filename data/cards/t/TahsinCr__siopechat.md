# TahsinCr/siopechat

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/TahsinCr/siopechat) · [官网](https://pypi.org/project/siopechat/) · 个人维护

**终端分栏工作区：键盘集中管理多 AI 网页聊天与存档**

基于 Textual 的终端应用，把 ChatGPT、Gemini、Claude、Grok 的网页会话聚合到分栏界面，最多 10 个窗格并排对比回答。依赖已有浏览器登录会话，不连接官方开发者 API，无需 API key 或额外订阅。提供多账号切换、模型选择、语音听写、本地 SQLite 存档检索、项目与提示模板管理、文件附件与 artifact 预览、9 主题与 24 种界面语言。网页订阅额度决定可用模型与用量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Firefox/Chromium 系浏览器自动导入登录会话，无需 API key
- 最多 10 个窗格并排对比不同模型回答，各窗格独立账号/模型上下文
- 本地 SQLite 存档全文检索，支持 Markdown/JSON 导出与临时会话
- 实时语音听写与本地音频文件转写，可指定 STT 提供方与语言

## 适用场景

- 在一个终端里同时使用多个 AI 网页账号并排对比回答
- 管理长期项目上下文并检索历史对话
- 在终端内用语音输入或转写音频文件

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **Bring ChatGPT, Gemini, Claude, and Grok web chats together in one keyboard-first terminal workspace.**
> L19: > **Scope note:** SiopeChat is an independent client for web chat sessions. It uses your existing browser sessions 
> L100: |**[SiopeChat][repository]** *(this repo)*|Split-pane Textual terminal workspace|Daily multi-model chatting, side-

## 星数曲线

```mermaid
xychart-beta
    title "TahsinCr/siopechat 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 15, 15]
```

2026-12-21 10 → 2026-12-28 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d6b1f739bf6f` · [字段定义](../../DATASET.md)*
