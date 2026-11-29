# ghorbelhamdi/buddy-android

⭐ 349 · Java · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护

**给 Android 用户的悬浮球 AI 助手：代读屏、点击与输入**

一个 Android 悬浮气泡应用，接入 Claude Code、Codex、OpenCode、Antigravity、Grok、Copilot、Pi 等 agent，通过无障碍服务读取屏幕并执行点击、输入、滚动等操作，完成发消息、购物、智能家居等任务。agent 在应用内的 Alpine Linux（proot）中运行，经本地 MCP 服务器调用手机工具；发送/支付/删除类操作默认需用户批准。支持多 agent 协作、通知自动化、例行任务、内置浏览器与手机上运行本地模型（llama.cpp）。需 Android 11+ 64 位，无需 root、adb 或 PC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 悬浮气泡内多个 agent（Claude Code/Codex/OpenCode/Grok 等）代操作手机应用
- 发送、发布、购买、删除前强制用户批准（Buddy 侧硬限制）
- 手机本地运行 Gemma/Qwen（llama.cpp，NPU/GPU/CPU）或连接电脑上的 Ollama/LM Studio/llama.cpp
- 多 agent 团队模式：leader+workers、pipeline、doer+checker

## 适用场景

- 用自然语言让 AI 代发消息、比价购物、操作设置
- 收到 WhatsApp 客户询问时按预设话术自动回复
- 把已完成的任务步骤存为例行任务一键重跑
- 在手机上让 agent 生成并安装一个简单 APK 应用

## 场景标签

`AI 助手` `GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L15: Type or say what you want, like "reply to Sam that I'm running late" or "add a Switch 2 to my Amazon cart". Buddy r
> L67: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 101 --> 371
    line [134, 137, 138, 141, 146, 148, 156, 123, 198, 209, 216, 218, 223, 232, 249, 269, 288, 294, 303, 308, 313, 318, 325, 333, 340, 344, 349]
```

2026-10-27 134 → 2026-11-29 349（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1d2a754e0f36` · [字段定义](../../DATASET.md)*
