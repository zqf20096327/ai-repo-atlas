# zjw1918/WeiAssist

⭐ 19 · Kotlin · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/zjw1918/WeiAssist) · 个人维护 · 中文 README

**在 Android 手机上替用户操作手机的开源 AI 助手**

基于 Android 无障碍服务的 AI agent 应用，直接操作手机上的应用、运行 Linux 命令（经 Termux）、处理照片与文件，并支持多任务并行。提供三种 AI 引擎：内置 Pi、可安装的 DeepSeek Harness 与 Antigravity CLI；可选把手机经 magpie 变为局域网 AI 网关。支持 Telegram 远程对话与语音输入（需自建 Mac 端转写服务器）。无自有服务器，密钥经 Android Keystore 存于本机。安装需 Android 8.0+ 的 APK。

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

- 三种 AI 引擎可选（Pi 内置 / DeepSeek Harness / Antigravity，均经 Termux 集成）
- 内置 magpie AI 网关：订阅与密钥以一份 API 供本机、其他应用与局域网设备使用
- 手机任务经无障碍服务操作应用，Send/Pay/Delete 等操作前询问确认
- DeepSeek Harness 支持并行 subagents，每个有独立实时卡片

## 适用场景

- 让 AI 代为操作手机上的应用完成任务
- 外出时经 Telegram 远程指挥家中手机干活
- 把手机当 AI 网关给局域网内其他设备共用订阅

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: WeiAssist is an open-source AI agent that operates your Android phone for you, with no server in between. It uses
> L157: - **Three AI engines:** Pi built in, or DeepSeek Harness or Google's Antigravity in Termux, all with the same phon
> L170: - **Phone tasks:** it can use your apps, and asks before anything like Send, Pay or Delete. After one Wireless

## 星数曲线

```mermaid
xychart-beta
    title "zjw1918/WeiAssist 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-04 13 → 2027-01-02 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `02f7c517452d` · [字段定义](../../DATASET.md)*
