# ghorbelhamdi/buddy-android

⭐ 595 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护

**悬浮气泡 AI 助手：让编码 Agent 代你操作 Android 手机**

Android 悬浮气泡应用，在手机内的 Alpine Linux（proot）环境中运行 Claude Code、Codex、OpenCode、Antigravity CLI、Grok Build、Copilot CLI 等编码 Agent，通过本地 MCP 服务器连接无障碍服务，实现读屏、点击、输入等手机操作；发送、支付、删除等动作前强制弹出审批卡。使用用户已有订阅计划，无需 PC、adb、root 或 API key。通过 APK 或 F-Droid 分发，支持多 Agent 协作团队、后台模式、例程与手机端 llama.cpp 本地模型。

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

- 在手机内 Linux 环境运行 Claude Code/Codex/OpenCode 等 Agent，经本地 MCP 驱动无障碍服务操作手机
- 发送/发布/购买/删除前由 Buddy 本体强制审批，本地工具仅监听 127.0.0.1
- 支持多 Agent 团队协作（leader+workers、pipeline、doer+checker）与后台隐形屏幕执行
- 手机端 llama.cpp 运行 Gemma/Qwen 本地模型（NPU/GPU/CPU），或连接电脑上的 Ollama/LM Studio/llama.cpp 服务器

## 适用场景

- 用自然语言让 Agent 代回消息、加购物车、操作智能家居
- 根据通知自动回复（如 WhatsApp 客服）
- 离线场景下用手机端本地模型执行简单任务
- 把手机工具作为 MCP 服务器供本机 Agent 会话调用

## 场景标签

`GUI 自动化` `AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L70: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r
> L63: Buddy app / bubble ──► Buddy's Linux (Alpine via proot): claude, codex, opencode, agy, grok, copilot or pi

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 291 --> 622
    line [318, 325, 333, 340, 344, 349, 356, 360, 366, 372, 383, 386, 396, 409, 429, 439, 442, 447, 498, 520, 528, 548, 556, 564, 573, 585, 595]
```

2026-11-24 318 → 2026-12-23 595（+277）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `769c4189be01` · [字段定义](../../DATASET.md)*
