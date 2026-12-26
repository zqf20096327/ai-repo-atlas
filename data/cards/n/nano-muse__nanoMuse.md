# nano-muse/nanoMuse

⭐ 5,010 · Kotlin · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/nano-muse/nanoMuse) · [官网](https://nanomuse.cn/) · 个人维护 · 中文 README

**覆盖手机/桌面/浏览器的开源自托管个人 agent**

一个可部署在用户自己设备上的个人 AI agent：手机 APK、桌面应用、Web 控制台与自托管 relay 均在同一仓库，GPL-3.0-or-later。它以 Linux shell、浏览器、MCP 服务器和屏幕操作（Hands）执行任务，支持关闭应用后按计划运行例程、跨设备派发任务（@Mac 前缀）、可编辑的 Markdown 记忆文件，并在删除/发送/支付等不可撤销操作前请求确认。模型来源为社区 relay 免费额度或用户自备的 32 家 provider 密钥；登录与验证码交还给用户完成。iOS 不支持屏幕操作。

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

- 手机/桌面/浏览器多端共享同一账号与对话，relay 可自托管
- 通过 shell、浏览器、MCP 与屏幕截图操作无 API 的应用
- 关闭应用后仍按计划运行例程与定时目标
- 记忆、人格与唤醒时机为可读可编辑的 Markdown 文件

## 适用场景

- 在手机上说一句话让 PC 上的 agent 代为执行
- 让 agent 每天早晨生成定制信息流
- 通过飞书/钉钉/企业微信/Telegram 与 agent 对话
- 用自备密钥把 agent 完全留在自己家中运行

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: **nanoMuse is an open-source personal agent for every device you own.** One agent with a name and a look of its own
> L79:  Does things. A Linux shell, a browser, MCP servers and skills, and, with Hands on, the apps on your phone and the 
> L89:  Any model. The relay's allowance, your own key at one of thirty-two providers (Bailian, OpenRouter, OpenAI, Gemini

## 星数曲线

```mermaid
xychart-beta
    title "nano-muse/nanoMuse 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3603 --> 5092
    line [3727, 3750, 3772, 3787, 3817, 3839, 3872, 3891, 3906, 4009, 4148, 4330, 4425, 4456, 4477, 4508, 4545, 4569, 4633, 4655, 4714, 4747, 4782, 4845, 4885, 4920, 4968]
```

2026-11-27 3,727 → 2026-12-26 4,968（+1,241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d8f63ab70a06` · [字段定义](../../DATASET.md)*
