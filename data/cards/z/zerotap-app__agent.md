# zerotap-app/agent

⭐ 16 · Kotlin · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/zerotap-app/agent) · [官网](https://zerotap.app/agent) · 组织维护

**让 AI 读取并操控 Android 手机的 MCP 服务器应用**

一款 Android 应用：通过 Accessibility Service 以结构化文本读取屏幕内容，并提供 30 多个工具（点击、滑动、输入、导航、截图、音量/亮度等），通过内置 MCP 服务器（HTTP + token）暴露给 Claude、ChatGPT、Cursor 等任意 MCP 客户端。无需 root、USB 或 ADB。应用本身不含 AI（README 明确说明），由所选模型决定调用哪个工具；支持从 APK 安装或源码构建，需 JDK 17 与 Android SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以结构化文本（而非像素）向 AI 描述屏幕，兼容纯文本模型
- 30+ 工具逐项开关控制，联系人/短信/电话/位置默认关闭
- 内置 MCP 服务器（HTTP + Bearer token），支持任意 MCP 客户端接入
- 无需 root、USB 线或 ADB

## 适用场景

- 让 Claude 或 Cursor 之类的客户端代我在手机上发消息、订日程
- 自然语言控制手机上的任意应用，无需应用提供 API
- 让 AI 帮我在手机上搜索并打开药店导航

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The open-source app that lets AI see your Android screen, tap and type.
> L70: In zerotap agent, turn on **MCP server**. You get an address and a token, ready to copy. The phone and the computer
> L162: There is no AI inside. The agent describes the screen, the AI picks a tool, the agent carries it out, and the AI l

## 星数曲线

```mermaid
xychart-beta
    title "zerotap-app/agent 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-31 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `507a6f0d45e2` · [字段定义](../../DATASET.md)*
