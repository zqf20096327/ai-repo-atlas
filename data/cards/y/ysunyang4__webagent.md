# ysunyang4/webagent

⭐ 217 · JavaScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/ysunyang4/webagent) · [官网](blog.ycu.de5.net) · 个人维护 · 中文 README

**将网页 AI 助手接入本地 Nexus 执行层的浏览器扩展**

Chromium 浏览器扩展（Manifest V3），作为 Nexus 本地执行层的配套桥接：把 DeepSeek、Gemini、Google AI Studio、Kimi、Qwen、Z.ai、Duck.ai 等网页聊天接入本地 127.0.0.1:8787 运行时，使网页模型可读取授权工作区文件、运行脚本与 shell 命令、编辑代码并调用本地 MCP 工具，无需 API key。默认每次工具调用需手动点击 Run，支持隐私脱敏、速率限制、多语言 UI 与跨会话交接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向网页 AI 聊天注入站点自适应的工具执行钩子，免 API key
- 默认手动审批：每个工具调用显示 Run/Reject 卡片
- regex 过滤对 API key、密码、绝对路径做发送前脱敏
- 支持 en-US/zh-CN/ja-JP/de-DE 四语言与跨会话状态交接

## 适用场景

- 让网页版 DeepSeek/Kimi 直接读写本地工作区文件与脚本
- 无 API key 情况下通过网页聊天调用本地 MCP 工具
- 对网页 AI 编程助手做手动审批的本地代码执行工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: **WebAgent** is the Chromium browser extension companion to **Nexus** (*The Local Execution Layer for AI*). It conn
> L70: **ChatGPT does not use WebAgent.** From 2.0.3 it connects to Nexus directly through Nexus's built-in MCP tunnel (Se

## 星数曲线

```mermaid
xychart-beta
    title "ysunyang4/webagent 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 153 --> 222
    line [158, 167, 176, 185, 187, 188, 193, 195, 197, 198, 199, 201, 203, 205, 206, 208, 209, 211, 217]
```

2026-11-19 158 → 2026-12-18 217（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bc70f57d5c4d` · [字段定义](../../DATASET.md)*
