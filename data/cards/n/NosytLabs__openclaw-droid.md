# NosytLabs/openclaw-droid

⭐ 36 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/NosytLabs/openclaw-droid) · [官网](https://github.com/NosytLabs/openclaw-droid) · 个人维护

**Android 上通过 Termux 运行 OpenClaw 网关的一键安装器**

将博客指南自动化为单个 shell 脚本的安装器：在 Termux 中安装 proot-distro 与 Ubuntu 容器，再安装 Node.js 22 与 openclaw，并创建 Bionic Bypass（hijack.js 屏蔽网络接口枚举）。用户随后运行 openclaw config 配置网关、LLM 模型与 Telegram/WhatsApp 通道，以 127.0.0.1 回环绑定启动网关。无 Root 要求，README 附 Termux 按键技巧与 dpkg/绑定崩溃排查。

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

- 单条 curl 命令自动完成 Termux→Ubuntu→Node 22→OpenClaw 全流程
- Bionic Bypass 劫持 os.networkInterfaces（/root/hijack.js + NODE_OPTIONS）
- 配置向导支持 Telegram 配对与 WhatsApp 通道接入
- Termux + proot-distro 运行，无需 Root

## 适用场景

- 在 Android 手机上本地运行 OpenClaw 网关
- 通过 Telegram 配对在移动端接入 LLM 网关
- 无 Root 设备上按社区指南自动部署 Node 环境

## 场景标签

 · 领域:移动端开发工具/LLM基础设施

## 证据(README 行号)

> L5: This installer automates the exact steps from the "Bionic Bypass" guide to run OpenClaw on Android using Termux and 
> L48: Run the configuration wizard to set up your Gateway, LLM Models, and Social Channels (Telegram/WhatsApp):

## 星数曲线

```mermaid
xychart-beta
    title "NosytLabs/openclaw-droid 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-12-11"]
    y-axis "stars" 35 --> 38
    line [37, 36, 36]
```

2026-11-12 37 → 2026-12-11 36（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2f9793c73790` · [字段定义](../../DATASET.md)*
