# michelbr84/GarraRUST

⭐ 19 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/michelbr84/GarraRUST) · [官网](https://garraia.org) · 个人维护

**本地优先的个人 AI 助手框架：单二进制接入多消息渠道**

以 Rust 编写的单二进制 AI agent 框架，将个人助手接入 Telegram、Discord、Slack、WhatsApp 与 iMessage 渠道。状态（会话、记忆、配置、凭据）全部存于本机，无遥测回传；提供 AES-256-GCM 加密凭据库、热重载配置、基于本地嵌入的记忆系统，默认巴西葡萄牙语人设（可切换中性英文）。通过脚本安装预编译二进制或 cargo 源码构建；Linux 二进制依赖 glibc 2.35（Ubuntu 22.04+/Debian 12+），另有 Tauri 桌面应用与 Android Termux 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单自包含原生二进制运行 agent，接入 5 个消息渠道
- AES-256-GCM 加密凭据库与热重载配置
- 基于本地嵌入的记忆系统，配合 Ollama 可全离线运行
- 提供 Tauri 桌面应用（托盘 + Ctrl+Space 聊天栏）与 Termux 构建

## 适用场景

- 在 Telegram/Discord/WhatsApp 等渠道运行个人 AI 助手
- 需要数据不出本机的本地优先 agent 部署
- 在 Android Termux 上运行命令行 AI 助手

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The secure, lightweight open-source framework for AI agents — written in Rust, born in Brazil.
> L28: **A personal AI assistant that runs on your machine.** One self-contained
> L44: Ollama for a fully offline setup (set

## 星数曲线

```mermaid
xychart-beta
    title "michelbr84/GarraRUST 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `8f6f4d65ac93` · [字段定义](../../DATASET.md)*
