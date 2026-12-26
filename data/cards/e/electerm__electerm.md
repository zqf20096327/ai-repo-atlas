# electerm/electerm

⭐ 15,938 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/electerm/electerm) · [官网](https://electerm.org) · 个人维护 · 中文 README

**开源终端/SSH/SFTP/RDP/VNC 客户端，内置 AI 助手**

基于 Electron 的跨平台终端客户端，支持 SSH、SFTP、FTP、Telnet、串口、RDP、VNC、Spice 连接，覆盖 Linux/macOS/Windows/Android/HarmonyOS/iOS。核心功能包括书签同步（GitHub/Gitee gist/WebDAV）、Zmodem/Trzsz 传输、SSH 隧道与跳板、代理、多语言界面与主题定制。AI 部分：集成多格式 LLM API（OpenAI Chat Completions/Responses、Anthropic Messages）提供命令建议、脚本编写、终端内容解释及可直接执行终端操作的 Agent 模式，另有 MCP widget 供外部工具接入。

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

- 支持 SSH/SFTP/FTP/Telnet/串口/RDP/VNC/Spice 多协议客户端
- AI 助手支持 OpenAI 与 Anthropic 多种 API 格式，含直接执行终端操作的 Agent 模式
- MCP（Model Context Protocol）widget 供 AI 助手与外部工具集成
- 书签与数据可同步到 GitHub/Gitee gist、WebDAV 或 electerm cloud

## 适用场景

- 在多平台上统一管理 SSH/SFTP 远程连接与文件传输
- 让 AI 助手建议命令、解释终端输出或代为执行终端操作
- 通过 MCP 将终端能力接入外部 AI 工具
- 多设备间同步服务器书签与配置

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 15704 --> 15959
    line [15725, 15732, 15733, 15740, 15749, 15760, 15770, 15781, 15784, 15790, 15805, 15826, 15834, 15838, 15847, 15851, 15864, 15869, 15880, 15885, 15891, 15898, 15907, 15917, 15928, 15934, 15938]
```

2026-11-27 15,725 → 2026-12-26 15,938（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `412104cc150c` · [字段定义](../../DATASET.md)*
