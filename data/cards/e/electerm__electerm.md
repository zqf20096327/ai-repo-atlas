# electerm/electerm

⭐ 16,006 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/electerm/electerm) · [官网](https://electerm.org) · 个人维护 · 中文 README

**开源多协议终端客户端：SSH/SFTP/RDP/VNC 等连接管理与 AI 助手**

基于 Electron 的跨平台终端/远程连接客户端，支持 SSH、SFTP、FTP、Telnet、串口、RDP、VNC、Spice 协议，覆盖 Linux、macOS、Windows、Android、HarmonyOS、iOS。功能包括书签同步（GitHub/Gitee gist/WebDAV/自有服务器）、多种认证方式（公钥、密码、OTP、PKCS#11 智能卡）、Zmodem/Trzsz 传输、隧道与连接跳板、多语言界面。AI 方面内置助手（支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages API 格式）用于命令建议、脚本编写、终端内容解释，并提供 MCP widget 供外部工具接入。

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

- SSH/SFTP/FTP/Telnet/串口/RDP/VNC/Spice 多协议客户端
- AI 助手支持 OpenAI 与 Anthropic API 格式，含可直接执行终端操作的 agent 模式
- MCP (Model Context Protocol) widget 供 AI 助手与外部工具集成
- 书签与数据同步到 gist/WebDAV/electerm cloud 等多种后端

## 适用场景

- 统一管理多台服务器的 SSH/SFTP 连接与文件传输
- 让 AI 助手解释终端输出或代为执行命令操作
- 需要 RDP/VNC 远程桌面与终端合一的工具
- 在 Windows/macOS/Linux/Android/HarmonyOS/iOS 上使用同一终端工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: electerm is an open-source terminal that supports SSH, SFTP, Telnet, serial connections, RDP, VNC, Spice, and FTP (
> L66: - AI assistant integration (supporting multiple LLM API formats — OpenAI Chat Completions, OpenAI Responses, and An
> L67: - MCP (Model Context Protocol) widget for AI assistants and external tools integration - see MCP Widget Usage Guide

## 星数曲线

```mermaid
xychart-beta
    title "electerm/electerm 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 15714 --> 16032
    line [15740, 15749, 15760, 15770, 15781, 15784, 15790, 15805, 15826, 15834, 15838, 15847, 15851, 15864, 15869, 15880, 15885, 15891, 15898, 15907, 15917, 15928, 15934, 15938, 15963, 15977, 16006]
```

2026-12-01 15,740 → 2026-12-30 16,006（+266）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ea45937b66e1` · [字段定义](../../DATASET.md)*
