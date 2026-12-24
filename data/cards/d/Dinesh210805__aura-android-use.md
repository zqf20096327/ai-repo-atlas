# Dinesh210805/aura-android-use

⭐ 32 · Kotlin · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Dinesh210805/aura-android-use) · [官网](https://aura-android-use.vercel.app) · 个人维护

**让 AI 像人一样操作 Android 手机的端侧 agent + 手机内 MCP 服务器**

AURA 是一个运行在 Android 手机上的 agent：读取屏幕内容后在真实应用中点击、输入、滚动，可通过语音（唤醒词）、文字或按键触发。它同时把 50+ 工具暴露为手机内的 MCP 服务器，电脑上的 MCP 客户端可经局域网 WebRTC 连接操作手机。LLM 与 API key 由用户自选，工具调用经安全门控，无需 root。由个人开发者独立维护，AGPL-3.0 许可，README 列明已知缺陷如部分应用拒绝无障碍点击、内嵌浏览器无法 Google 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机内 MCP 服务器暴露 50+ 工具，电脑端 MCP 客户端可经 LAN WebRTC 操作手机
- 支持多家 LLM 提供商及任意 OpenAI 兼容端点，用户自带 API key
- 无障碍树结合端侧视觉模型（YOLOv8+OCR）理解屏幕，按编号元素操作
- 离线唤醒词（sherpa-onnx）、Gemini Live 对话模式与安全门控

## 适用场景

- 语音让手机替我发消息、开暗色模式等日常操作
- 让电脑上的 Claude Code 或 Cursor 操控真机测试自己的应用
- 自动化重复性手机操作任务

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An AI that uses your Android phone the way you do.
> L77: **🔌 An MCP server inside the phone.** The same 50+ tools are exposed over the
> L87:  AURA architecture: you talk or type; Conversation mode streams audio to Gemini Live and voice commands go through 

## 星数曲线

```mermaid
xychart-beta
    title "Dinesh210805/aura-android-use 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-22", "2026-12-24"]
    y-axis "stars" 26 --> 33
    line [27, 28, 29, 28, 30, 31, 32, 32]
```

2026-11-25 27 → 2026-12-24 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8902f0d95117` · [字段定义](../../DATASET.md)*
