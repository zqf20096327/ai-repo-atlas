# electerm/electerm

⭐ 15,885 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/electerm/electerm) · [官网](https://electerm.org) · 个人维护 · 中文 README

**跨平台终端/SSH/SFTP/RDP/VNC 客户端，内置 AI 助手**

基于 Electron 的开源终端与远程连接客户端，支持终端/文件管理器功能及 ssh/sftp/ftp/telnet/serialport/RDP/VNC/Spice 协议，覆盖 Windows/macOS/Linux/Android/HarmonyOS/iOS，含旧系统与国产 Linux 发行版（UOS/Kylin/LoongArch/RISC-V）。提供公钥/密码/证书等多种认证、Zmodem/Trzsz 传输、隧道与跳板、主题定制、代理、书签同步（gist/webdav/自有云）。AI 部分：集成多种 LLM API 格式的助手（命令建议、脚本编写、解释终端内容、agent 模式直接执行终端操作），并提供 MCP widget 供外部工具接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 95,50 位贡献者
- 涨星:近 1 天 **+8**(自 20261016 起算)
- 安装:npm 包 `electerm` 月下载 4,275
- 平台:WINDOWS / MACOS / LINUX / ANDROID / IOS / WEB · 协议:OPENAI-API / MCP

## 能力要点

- 支持 ssh/sftp/ftp/telnet/serialport/RDP/VNC/Spice 多协议客户端
- AI 助手支持 OpenAI Chat Completions/Responses 与 Anthropic Messages 格式，含 agent 模式执行终端操作
- MCP widget 供 AI 助手与外部工具集成
- 覆盖 x64/arm64/riscv64/ppc64le/LoongArch 等多架构与多平台

## 适用场景

- 在统一客户端里管理多台服务器的 SSH/SFTP 连接
- 让 AI 助手建议命令或直接代为执行终端操作
- 在 UOS/Kylin/LoongArch 等国产或旧系统环境使用终端工具
- 通过 MCP widget 把终端能力接入外部 AI 工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Open-sourced terminal/ssh/sftp/telnet/serialport/RDP/VNC/Spice/ftp client(Linux, Mac, Windows, Android, HarmonyOS, 
> L53: - AI assistant integration (supporting multiple LLM API formats — OpenAI Chat Completions, OpenAI Responses, and An
> L54: - MCP (Model Context Protocol) widget for AI assistants and external tools integration - see MCP Widget Usage Guide

## 星数曲线

```mermaid
xychart-beta
    title "electerm/electerm 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 15640 --> 15901
    line [15661, 15662, 15671, 15675, 15682, 15693, 15712, 15725, 15732, 15733, 15740, 15749, 15760, 15770, 15781, 15784, 15790, 15805, 15826, 15834, 15838, 15847, 15851, 15864, 15869, 15880]
```

2026-11-19 15,661 → 2026-12-18 15,880（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8e0b7667f988` · [字段定义](../../DATASET.md)*
