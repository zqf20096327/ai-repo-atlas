# TahsinCr/siopechat

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/TahsinCr/siopechat) · [官网](https://pypi.org/project/siopechat/) · 个人维护

**键盘优先终端工作区：统一管理四家 AI 网页聊天账号**

面向使用 ChatGPT/Gemini/Claude/Grok 网页版订阅的用户，把这些网页聊天会话整合进一个分屏终端客户端：通过导入或临时浏览器登录已有网页会话（无需 API key），提供多账号切换、最多 10 个窗格的并排对话、实时流式输出与令牌速率显示、语音听写与本地音频转录、本地 SQLite 归档与全文检索、项目管理与 @ 上下文引用，以及基于后台守护进程的定时提示任务。README 明确其不接入官方开发者 API，也不替代 Codex、Claude Code 等编码代理；可用模型与配额取决于用户的网页订阅层级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动导入 Firefox/Chromium 系浏览器已登录网页会话，无需 API key
- 最多 10 个分屏窗格，各窗格独立账号/模型/思考力度配置
- 实时语音听写与本地音频文件转录（/voice、/voice-file）
- 本地 SQLite 归档、全文检索与 Markdown/JSON 导出

## 适用场景

- 在终端里同时对比多家 AI 网页版的回答
- 同一服务商管理个人+工作多个账号
- 用定时任务在后台自动跑摘要或提醒
- 离线搜索和导出历史对话归档

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **Bring ChatGPT, Gemini, Claude, and Grok web chats together in one keyboard-first terminal workspace.**
> L19: > **Scope note:** SiopeChat is an independent client for web chat sessions. It uses your existing browser sessions 

## 星数曲线

```mermaid
xychart-beta
    title "TahsinCr/siopechat 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 15, 15]
```

2026-12-21 10 → 2026-12-29 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7a1cc6504722` · [字段定义](../../DATASET.md)*
