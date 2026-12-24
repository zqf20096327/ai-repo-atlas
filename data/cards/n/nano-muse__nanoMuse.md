# nano-muse/nanoMuse

⭐ 4,885 · Kotlin · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/nano-muse/nanoMuse) · [官网](https://nanomuse.cn/) · 个人维护 · 中文 README

**开源个人 agent：在手机/桌面/浏览器上代你执行任务**

开源个人 agent，覆盖 Android、iOS、Windows/macOS/Linux 与浏览器，围绕一个账号在多设备间共享会话。各设备运行本地 agent（Linux shell、浏览器、MCP 服务器与技能；开启 Hands 后通过屏幕操作手机应用与桌面窗口），删除/发送/支付等不可撤销操作前须用户确认。记忆为可读可编辑的 Markdown 文件，定时任务与例程在应用关闭后继续运行。模型通过社区 relay 免费额度、31 个 provider 的自有 key 或自建 relay 提供；代码 GPL-3.0-or-later，iOS 无屏幕操作能力。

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

- 多设备一套账号：手机/桌面/网页共享会话，任务可跨设备指派（@Mac）
- 屏幕即操作手段：无 API 的手机应用与桌面窗口可被操作，登录/验证码交还用户
- 不可撤销操作前置确认，记忆与唤醒规则为可编辑 Markdown
- 可自建 relay 与自托管（Docker/self-host 脚本）

## 适用场景

- 在手机上吩咐 agent，让它在电脑上代为执行任务
- 让 agent 定时检查目标、关闭应用后继续跑例程
- 自托管 relay，保持数据不出本机

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: **nanoMuse is an open-source personal agent for every device you own.** One agent with a name and a look of its own
> L77:  Does things. A Linux shell, a browser, MCP servers and skills, and, with Hands on, the apps on your phone and the 
> L87:  Any model. The relay's allowance, your own key at one of thirty-one providers (Bailian, OpenRouter, OpenAI, Gemini

## 星数曲线

```mermaid
xychart-beta
    title "nano-muse/nanoMuse 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3541 --> 5007
    line [3663, 3708, 3727, 3750, 3772, 3787, 3817, 3839, 3872, 3891, 3906, 4009, 4148, 4330, 4425, 4456, 4477, 4508, 4545, 4569, 4633, 4655, 4714, 4747, 4782, 4845, 4885]
```

2026-11-25 3,663 → 2026-12-24 4,885（+1,222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `689f9e527478` · [字段定义](../../DATASET.md)*
