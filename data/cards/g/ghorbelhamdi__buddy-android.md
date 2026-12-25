# ghorbelhamdi/buddy-android

⭐ 612 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护

**悬浮气泡式 Android AI 助手：让 coding agent 替你操作手机**

一个带无障碍服务的 Android 应用，在悬浮聊天气泡中运行 Claude Code、Codex、OpenCode、Antigravity CLI、Grok、Copilot、Pi 等 agent，由其读取屏幕、点击、输入来完成发消息、购物、智能家居等任务。agent 通过应用内 Alpine proot Linux 运行，经本地 MCP 服务器（127.0.0.1）调用手机工具；发送/支付/删除类操作前强制弹出审批卡。支持后台模式、多 agent 协作、通知响应、例程、内置浏览器与手机端 llama.cpp（NPU/GPU/CPU）或电脑端 Ollama/LM Studio 本地模型。无需 root、adb 或 PC。提供 APK 与 F-Droid 安装，源码用 Gradle 构建。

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

- 悬浮气泡内多 agent 聊天，读取屏幕并代为点击、输入
- 本地 MCP 手机工具 + 发送/支付/删除前强制审批卡
- 手机端 llama.cpp 运行 Gemma/Qwen（NPU/GPU/CPU），支持电脑端 Ollama/LM Studio/llama.cpp server
- 多 agent 团队协作、后台模式、例程回放、在手机上构建并安装 APK

## 适用场景

- 用自然语言让 agent 代发消息、比价购物、操作设置
- 离线场景下用手机端本地模型执行简单手机操作
- 多个 agent 分工协作完成跨应用的多步任务
- 把手机工具作为 MCP server 提供给自己的 Claude Code/Codex 会话

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L16: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L18: Type or say what you want, like "reply to Sam that I'm running late" or "add a Switch 2 to my Amazon cart". Buddy r
> L70: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 306 --> 639
    line [333, 340, 344, 349, 356, 360, 366, 372, 383, 386, 396, 409, 429, 439, 442, 447, 498, 520, 528, 548, 556, 564, 573, 585, 595, 607, 612]
```

2026-11-26 333 → 2026-12-25 612（+279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4aa99bb59402` · [字段定义](../../DATASET.md)*
