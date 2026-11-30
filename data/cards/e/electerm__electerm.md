# electerm/electerm

⭐ 15,740 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/electerm/electerm) · [官网](https://electerm.org) · 个人维护 · 中文 README

**跨平台终端/ssh/sftp 客户端，内置 AI 助手与 MCP 集成**

基于 Electron 的开源终端客户端，覆盖 ssh/sftp/ftp/telnet/serialport/RDP/VNC/Spice 连接与文件管理，支持 Linux、macOS、Windows、Android、HarmonyOS、iOS 及 UOS、Kylin、LoongArch 等国产系统。AI 部分：内置 AI 助手（兼容 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三种 API 格式）用于命令建议、脚本编写、解释终端选中内容、创建书签/主题，并有直接执行终端操作的 agent 模式；另提供 MCP widget 供 AI 助手与外部工具接入。安装途径涵盖 brew、snap、winget、scoop、deb/rpm 仓库、npm 等。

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

- AI 助手兼容 OpenAI Chat Completions / Responses 与 Anthropic Messages API 格式
- agent 模式可直接执行终端操作
- MCP (Model Context Protocol) widget 供 AI 助手与外部工具集成
- 跨 7 类平台发行，含 HarmonyOS/iOS/UOS/Kylin/LoongArch/RISC-V

## 适用场景

- 一站式管理 ssh/sftp 远程连接与远程文件编辑
- 让 AI 助手建议命令、解释终端输出并代办终端操作
- 在国产 Linux 发行版或老旧系统上使用现代终端客户端
- 通过 MCP 将终端能力接入外部 AI 工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: Open-sourced terminal/ssh/sftp/telnet/serialport/RDP/VNC/Spice/ftp client(Linux, Mac, Windows, Android, HarmonyOS, 
> L52: - AI assistant integration (supporting multiple LLM API formats — OpenAI Chat Completions, OpenAI Responses, and An
> L53: - MCP (Model Context Protocol) widget for AI assistants and external tools integration - see MCP Widget Usage Guide

## 星数曲线

```mermaid
xychart-beta
    title "electerm/electerm 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 15419 --> 15769
    line [15475, 15491, 15501, 15506, 15513, 15519, 15448, 15574, 15597, 15610, 15615, 15625, 15631, 15638, 15645, 15656, 15661, 15662, 15671, 15675, 15682, 15693, 15712, 15725, 15732, 15733, 15740]
```

2026-10-28 15,475 → 2026-11-30 15,740（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a79af86e17c9` · [字段定义](../../DATASET.md)*
