# electerm/electerm

⭐ 15,898 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/electerm/electerm) · [官网](https://electerm.org) · 个人维护 · 中文 README

**跨平台开源终端/SSH/SFTP/RDP/VNC 客户端，带 AI 助手**

基于 Electron 的终端与远程连接客户端，支持 SSH、SFTP、FTP、Telnet、串口、RDP、VNC、Spice，覆盖 Linux/macOS/Windows/Android/HarmonyOS/iOS。功能包括多认证方式、Zmodem/Trzsz 传输、隧道与连接跳板、代理、书签同步、多语言界面。AI 部分：集成多种 LLM API 格式（OpenAI Chat Completions、OpenAI Responses、Anthropic Messages）提供命令建议、脚本编写、选中内容解释与 agent 模式执行终端操作，并提供 MCP widget 供外部工具接入。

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

- 终端/文件管理器与 SSH/SFTP/FTP/Telnet/串口/RDP/VNC/Spice 客户端合一
- AI 助手支持 OpenAI 与 Anthropic 多种 API 格式，含直接执行终端操作的 agent 模式
- MCP widget 支持 AI 助手与外部工具集成
- 支持书签同步至 GitHub/Gitee gist/WebDAV/自定义服务器/electerm 云

## 适用场景

- 在多平台统一管理 SSH/SFTP 远程连接与文件传输
- 用 AI 助手生成命令、解释终端输出并代为执行操作
- 通过书签同步在多设备间共享连接配置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: electerm is an open-source terminal that supports SSH, SFTP, Telnet, serial connections, RDP, VNC, Spice, and FTP (
> L65: - AI assistant integration (supporting multiple LLM API formats — OpenAI Chat Completions, OpenAI Responses, and An
> L66: - MCP (Model Context Protocol) widget for AI assistants and external tools integration - see MCP Widget Usage Guide

## 星数曲线

```mermaid
xychart-beta
    title "electerm/electerm 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 15653 --> 15920
    line [15675, 15682, 15693, 15712, 15725, 15732, 15733, 15740, 15749, 15760, 15770, 15781, 15784, 15790, 15805, 15826, 15834, 15838, 15847, 15851, 15864, 15869, 15880, 15885, 15891, 15898]
```

2026-11-22 15,675 → 2026-12-21 15,898（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `baf035480ac2` · [字段定义](../../DATASET.md)*
