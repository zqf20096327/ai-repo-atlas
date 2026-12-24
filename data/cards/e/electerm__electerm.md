# electerm/electerm

⭐ 15,934 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/electerm/electerm) · [官网](https://electerm.org) · 个人维护 · 中文 README

**面向开发者的跨平台终端/SSH/SFTP 客户端，含 AI 助手**

基于 Electron 的开源终端应用，作为 terminal/文件管理器及 ssh/sftp/ftp/telnet/serialport/RDP/VNC/Spice 客户端运行，覆盖 Linux、Mac、Windows、Android、HarmonyOS、iOS。功能包括多种认证方式、Zmodem/Trzsz、隧道与连接跳转、代理、书签同步（GitHub/Gitee gist/WebDAV 等）、快捷命令。AI 部分：集成多格式 LLM API（OpenAI Chat Completions/Responses、Anthropic Messages）提供命令建议、脚本编写、终端内容解释与直接执行终端操作的 agent 模式，另有 MCP widget。提供 brew/snap/winget/npm 等多种安装途径。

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

- 终端/SSH/SFTP 等多协议客户端，六平台分发
- AI 助手支持 OpenAI/Anthropic 多种 API 格式，含直接操作终端的 agent 模式
- MCP widget 供 AI 助手与外部工具接入
- 书签同步至 gist/WebDAV/自定义服务器/electerm 云

## 适用场景

- 管理多台服务器的 SSH/SFTP 连接与会话
- 在终端内用 AI 生成命令、解释报错并代为执行操作
- 通过 RDP/VNC/串口等协议连接远程或硬件设备
- 在 Android/HarmonyOS 等移动平台使用终端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: electerm is an open-source terminal that supports SSH, SFTP, Telnet, serial connections, RDP, VNC, Spice, and FTP (
> L65: - AI assistant integration (supporting multiple LLM API formats — OpenAI Chat Completions, OpenAI Responses, and An
> L66: - MCP (Model Context Protocol) widget for AI assistants and external tools integration - see MCP Widget Usage Guide

## 星数曲线

```mermaid
xychart-beta
    title "electerm/electerm 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15670 --> 15951
    line [15693, 15712, 15725, 15732, 15733, 15740, 15749, 15760, 15770, 15781, 15784, 15790, 15805, 15826, 15834, 15838, 15847, 15851, 15864, 15869, 15880, 15885, 15891, 15898, 15907, 15917, 15928]
```

2026-11-25 15,693 → 2026-12-24 15,928（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c157719f891d` · [字段定义](../../DATASET.md)*
