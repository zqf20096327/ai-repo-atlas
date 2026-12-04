# ys-ll/uniterm

⭐ 1,364 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**多协议一体化终端：SSH/RDP/数据库/K8s 管理，内置可执行命令的 AI Agent**

基于 Wails v3（Go 后端 + Vue 3 前端）的跨平台终端应用，覆盖 30+ 协议：SSH/Telnet/Mosh/串口终端、SFTP/SCP/SMB/WebDAV/S3 文件传输、RDP/VNC/SPICE 远程桌面、30+ 数据库客户端、Kubernetes 与 Docker/Podman/nerdctl 容器管理、服务器监控。AI 部分：内置 Agent 在终端内自主规划并多轮执行 shell 命令，通过 Anthropic/OpenAI 兼容 API 接入模型，提供四种执行确认模式、内置 MCP Server 供外部 agent 操作已保存连接，以及技能工作流与命令补全。提供 Windows/macOS/Linux/Android 预编译包与 Docker Web 多租户部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 在终端内自主规划并多轮执行 shell 命令，四种 oversight 确认模式
- 内置 MCP Server：外部 agent（Claude Code、Codex 等）可操作已保存连接，凭证不出应用
- 30+ 协议覆盖：终端、文件传输、远程桌面、30+ 数据库、K8s/容器管理
- 加密云同步五种模式（Git/WebDAV/SFTP/S3/SMB）与 11 语言界面

## 适用场景

- 在一个应用里管理服务器 SSH 连接、传文件和远程桌面
- 通过对话让 AI Agent 代为执行终端命令与运维任务
- 用自然语言查询数据库并编辑数据行
- 浏览器访问的 Docker 多租户部署给团队共用终端工作区

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  All-in-one terminal covering 30+ protocols — SSH, RDP, SFTP, databases, Kubernetes and more With a built-in AI Agen
> L40: Autonomous AI Agent that independently plans and executes multi-turn shell commands directly in your terminal.
> L29: Remote terminal, local & serial terminal, file transfer, remote desktop, database, containers, and server monitor —

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 871 --> 1408
    line [988, 991, 915, 1102, 1137, 1155, 1170, 1175, 1178, 1181, 1189, 1202, 1219, 1227, 1230, 1239, 1248, 1264, 1282, 1289, 1292, 1295, 1307, 1324, 1353, 1364]
```

2026-11-01 988 → 2026-12-04 1,364（+376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `97ceb50aee36` · [字段定义](../../DATASET.md)*
