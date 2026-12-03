# nano-muse/nanoMuse

⭐ 3,839 · Kotlin · GPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/nano-muse/nanoMuse) · [官网](https://nanomuse.cn/) · 个人维护 · 中文 README

**跨手机/桌面/浏览器的开源个人 agent，替你执行设备上的任务**

面向个人用户的开源 agent，覆盖 Android/iPhone/iPad/Windows/macOS/Linux/浏览器，围绕一个账号通过自托管 relay 同步设备与对话。机制上提供 Linux shell、浏览器、MCP 服务器与技能，开启 Hands 后通过屏幕操作手机应用与桌面窗口；删除、发送、支付等不可撤销动作前先请求确认；记忆与唤醒规则以可编辑的 Markdown 文件保存；可在应用关闭后按计划执行例行任务。模型来源为社区 relay 免费额度、自有 key 或已有订阅；GPL-3.0-or-later，可自托管。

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

- 每台设备运行本地 agent（Android 内 proot+Alpine 沙盒，桌面端为 DeepSeek Harness 插件），经 relay 互协任务
- 屏幕操作：截图方式控制无 API 的手机应用与桌面窗口（iOS 因系统限制不支持）
- 删除/发送/支付等不可撤销操作前先确认，登录与验证码交还用户
- 记忆、人设与唤醒时间为可读可编辑的 Markdown 文件

## 适用场景

- 在手机上说一句话，让家里电脑执行任务
- 让 agent 每天定时检查目标并写一份晨报
- 自托管 relay，让对话数据不出本机
- 接入飞书/钉钉/企业微信/Telegram 作为对话入口

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L27: **nanoMuse is an open-source personal agent for every device you own.** One agent with a name and a look of its own
> L67:  Does things. A Linux shell, a browser, MCP servers and skills, and, with Hands on, the apps on your phone and the 

## 星数曲线

```mermaid
xychart-beta
    title "nano-muse/nanoMuse 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 2371 --> 3972
    line [2899, 2935, 2980, 2504, 3324, 3384, 3411, 3436, 3463, 3482, 3511, 3530, 3557, 3581, 3603, 3618, 3628, 3637, 3663, 3708, 3727, 3750, 3772, 3787, 3817, 3839]
```

2026-10-31 2,899 → 2026-12-03 3,839（+940）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `aeb7ba34dc2d` · [字段定义](../../DATASET.md)*
