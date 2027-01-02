# Zfinix/droid

⭐ 21 · Kotlin · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Zfinix/droid) · [官网](https://droid.withaster.dev) · 组织维护

**Android 上的 AI 手机操作 agent：读屏、点击、输入，任意模型与 MCP/ACP 接入**

运行在 Android 8+ 64-bit ARM 手机上的应用（APK 分发），通过无障碍服务读取屏幕并执行点击、滑动、输入，以用户已有的账号在应用内完成任务。模型可选免费试用模型、本机自托管服务或 40 家带 key 的服务商；对话入口包括应用内聊天、Telegram、WhatsApp 与经 Photon 的 iMessage。对外通过 MCP 暴露手机屏幕作为工具，供 Claude Code、Codex、Cursor 等 MCP 客户端驱动，Zed 与 JetBrains 经 ACP 与其上的 agent 通信；连接需 Node 20、adb 与 USB/Wi-Fi/Tailscale。README 自述为实验性，免费试用模型服务保留日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 AsterA11yService 无障碍服务读屏、点按、滑动与输入
- 任意模型：免费无 key 模型、本机 Ollama/LM Studio 或 40 家 key 服务商
- MCP/ACP 对外开放：Claude Code、Codex、Cursor、Zed、JetBrains 均可驱动或对话
- 学习机制：/remember 记忆、/learn 保存例程为技能、运行后自评分并保留最短路径

## 适用场景

- 用自然语言让 AI 代为操作手机应用（如打开设置开启勿扰）
- 把手机屏幕作为工具接给电脑上的 Claude Code/Cursor 等 MCP 客户端
- 通过 Telegram/WhatsApp/iMessage 远程指挥手机上的 agent
- 录制重复操作例程并在后续自动复用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An agent that uses your Android phone the way you do. Run it on any model,
> L19: Droid (`dev.aster.probe`) gives an AI agent your phone's screen. An accessibility service lets it read, tap, swipe 
> L22: - **Any agent.** Claude Code, Codex, Cursor and any other MCP client use the phone's screen as a tool. Zed and JetB

## 星数曲线

```mermaid
xychart-beta
    title "Zfinix/droid 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 22
    line [11, 12, 13, 14, 15, 16, 17, 18, 20, 21, 21]
```

2026-12-03 11 → 2027-01-02 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1ca3750cbbb7` · [字段定义](../../DATASET.md)*
