# jeamy/pi-roam-termux-mobile

⭐ 23 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jeamy/pi-roam-termux-mobile) · 个人维护

**在 Android 手机侧载运行 Pi Roam 编码代理的实验性 App，SSH 与电脑配对**

将 Pi Roam（含编码代理）以 Android 应用形式在手机上运行的实验项目：内置 Termux 运行时（Node.js、bash、git、ripgrep、OpenSSH 等），服务器仅监听本机回环端口，前台服务保活；通过双向 SSH 与配对电脑互访双方的 Roam。README 以醒目警告标注为 alpha、危险、个人实验：代理在手机上不经确认执行 shell 命令、绕过部分 Android 限制、使用付费模型，仅建议在备用手机上使用，无保修与支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 手机与电脑双向 SSH 配对，互相访问对方的 Roam
- 内置 Termux 锁定的运行时（Node.js、bash、git、ripgrep、OpenSSH），带 SHA-256
- 仅监听 127.0.0.1:8798，前台服务保活，支持隧道重试与后台设置诊断
- 支持 VPN（NetBird/Tailscale）地址上的 sshd 供更多机器接入

## 适用场景

- 在备用 Android 手机上运行 Pi Roam 编码代理
- 手机与电脑之间互相操作对方的 Roam 会话
- 通过 VPN 让多台机器经 sshd 访问手机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: > - **AI agents run shell commands on your phone**, without asking before each one. They can delete or leak whatever
> L45: - Node.js 26.15.1, bash, git, ripgrep, npm, OpenSSH and more from Termux (`runtime/termux.lock`, with SHA-256)
> L58: 4. Sign in to a model provider in Roam.

## 星数曲线

```mermaid
xychart-beta
    title "jeamy/pi-roam-termux-mobile 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 23
    line [19, 20, 22, 22]
```

2026-12-30 19 → 2027-01-02 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7023a6bac8f1` · [字段定义](../../DATASET.md)*
