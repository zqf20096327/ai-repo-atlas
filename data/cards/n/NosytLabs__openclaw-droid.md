# NosytLabs/openclaw-droid

⭐ 36 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/NosytLabs/openclaw-droid) · [官网](https://github.com/NosytLabs/openclaw-droid) · 个人维护

**在 Android Termux 上自动安装运行 OpenClaw 网关的脚本**

一个安装脚本，自动化 Sagar Tamang 指南中的步骤：在 Android 设备上通过 Termux 与 proot-distro 的 Ubuntu 容器（无需 root）部署 Node.js 22、OpenClaw 及 "Bionic Bypass" 预加载脚本（屏蔽网络接口枚举）。安装后通过 openclaw config 向导配置网关、LLM 模型与 Telegram/WhatsApp 社交渠道，并启动网关。README 附手动步骤、Termux 操作提示与 dpkg 常见故障排查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条 curl|bash 命令自动完成 Termux→Ubuntu→Node.js→OpenClaw 全流程
- 通过 proot-distro 的 Ubuntu 容器运行，无需 root
- 支持 Telegram Bot Token 配对与 WhatsApp 渠道接入
- Bionic Bypass 预加载脚本修改 os.networkInterfaces

## 适用场景

- 在 Android 手机上运行 OpenClaw 网关
- 通过 Telegram/WhatsApp 与本地配置的 LLM 模型交互
- 按指南手动复现 Android 上的 OpenClaw 部署

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: An installer that automates the steps in
> L5: for running OpenClaw on Android: Termux + proot-distro Ubuntu (no root),
> L38: Run the configuration wizard to set up your Gateway, LLM Models, and Social Channels (Telegram/WhatsApp):

## 星数曲线

```mermaid
xychart-beta
    title "NosytLabs/openclaw-droid 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-25 36 → 2026-12-24 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a0e3a0e98d0b` · [字段定义](../../DATASET.md)*
