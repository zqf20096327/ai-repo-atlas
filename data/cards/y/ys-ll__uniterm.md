# ys-ll/uniterm

⭐ 1,408 · Go · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**内置 AI Agent 的跨平台一体化终端，支持 30+ 协议**

基于 Wails v3（Go 后端 + Vue 3 前端）的桌面终端应用，覆盖远程终端（SSH/Telnet/Mosh/串口）、文件传输（SFTP/SCP/SMB/WebDAV/S3 等）、远程桌面（RDP/VNC/SPICE）、30+ 数据库客户端和容器管理（Kubernetes/Docker/Podman/nerdctl）。AI 部分：可在终端中自主规划并多轮执行 shell 命令的 Agent，支持 Anthropic/OpenAI 兼容 API，内置 MCP Server 供外部 agent 调用，并提供 AI 补全与技能工作流。提供 Windows/macOS/Linux/Android 安装包、包管理器及 Docker 多租户部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 在终端内自主规划、执行并迭代多轮 shell 命令，提供四种执行确认模式
- 内置 MCP Server，外部 AI agent（Claude Code、Codex、Gemini CLI 等）可通过它执行命令与传输文件
- 30+ 数据库客户端支持 AI 自然语言查询，覆盖 MySQL/PostgreSQL/Oracle/达梦/人大金仓等
- 五种模式的加密云同步（Git/WebDAV/SFTP/S3/SMB）与 11 语言界面

## 适用场景

- 用 SSH/SFTP/RDP/VNC 集中管理服务器、NAS 与虚拟机
- 在终端里让 AI Agent 代为执行多步骤命令任务
- 一站式浏览 Kubernetes 集群与 Docker/Podman 容器
- 通过 AI 自然语言查询和编辑数据库数据

## 场景标签

 · 领域:开发运维工具/终端

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 30+ protocols
> L40: Autonomous AI Agent that independently plans and executes multi-turn shell commands directly in your terminal.
> L223: This is a personal hobby project maintained in the author's spare time, with no commercialization or sponsorship p

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1152 --> 1428
    line [1175, 1178, 1181, 1189, 1202, 1219, 1227, 1230, 1239, 1248, 1264, 1282, 1289, 1292, 1295, 1307, 1324, 1353, 1364, 1367, 1374, 1384, 1399, 1405]
```

2026-11-13 1,175 → 2026-12-12 1,405（+230）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `e35dc2acf3b4` · [字段定义](../../DATASET.md)*
