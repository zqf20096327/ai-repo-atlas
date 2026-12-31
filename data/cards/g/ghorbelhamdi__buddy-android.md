# ghorbelhamdi/buddy-android

⭐ 800 · Java · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ghorbelhamdi/buddy-android) · [官网](https://ghorbelhamdi.github.io/buddy-android/) · 个人维护

**让 AI agent 通过悬浮窗操作安卓手机的无障碍助手**

Android 应用（Android 11+，64-bit，无 root、无需 PC/adb），通过无障碍服务让 Claude Code、Codex、OpenCode、Antigravity、Grok、Copilot、Pi 等 agent 读取屏幕、点按与输入，代用户完成回复消息、购物、智能家居等操作；发送/发布/购买/删除前需用户批准。Agent 在应用内的 Alpine Linux（proot）中运行，经本地 MCP 服务器（127.0.0.1）调用手机工具。支持各 agent 沿用用户已有订阅，无需 API key；可选手机端 llama.cpp 本地模型或电脑端 Ollama/LM Studio/llama.cpp 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮气泡内运行多个 agent，无障碍服务代为读屏、点按、输入
- 敏感动作前的 Approve/Deny/Change 审批机制，本地 127.0.0.1 + 随机令牌
- 多 agent 团队协作（leader+workers、pipeline、doer+checker）与后台隐藏屏幕操作
- 手机端 llama.cpp（NPU/GPU/CPU）或电脑端 Ollama/LM Studio/llama.cpp 服务器本地模型

## 适用场景

- 用自然语言让 agent 代为回复消息、加入购物车、操作应用
- 多 agent 各自在不同应用并行比价或协作完成任务
- 离线场景下用手机本地模型执行简单指令
- 把手机工具作为 MCP 服务器接入自己的 Claude Code/Codex 会话

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L16: **A floating chat bubble that lets Claude Code, Codex, OpenCode, Antigravity, Grok, Copilot or Pi use your Android 
> L18: Type or say what you want, like "reply to Sam that I'm running late" or "add a Switch 2 to my Amazon cart". Buddy r
> L71: Buddy is a normal Android app with an accessibility service, the kind of permission screen readers use. The agent r

## 星数曲线

```mermaid
xychart-beta
    title "ghorbelhamdi/buddy-android 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 316 --> 844
    line [360, 366, 372, 383, 386, 396, 409, 429, 439, 442, 447, 498, 520, 528, 548, 556, 564, 573, 585, 595, 607, 612, 683, 716, 752, 783, 800]
```

2026-12-02 360 → 2026-12-31 800（+440）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `bb494b714aed` · [字段定义](../../DATASET.md)*
