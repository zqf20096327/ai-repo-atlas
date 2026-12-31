# ys-ll/uniterm

⭐ 1,503 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**内置 AI Agent 的一体化终端，支持 SSH/SFTP/RDP/VNC 等 40+ 协议**

基于 Wails v3 + Go + Vue 3 构建的跨平台终端应用：终端（SSH/Telnet/Mosh/串口等）、文件传输（SFTP/SMB/WebDAV/S3 等）、远程桌面（RDP/VNC/SPICE）、50+ 数据库客户端、Kubernetes 与容器管理、服务器监控。AI 部分包括可多轮自主规划执行 shell 命令的 Agent、MCP Server（供外部 AI agent 操作已保存连接）、技能工作流与智能补全。提供 Windows/macOS/Linux/Android 预编译包、Docker 多租户 Web 部署，支持 12 语言界面与加密云同步。作者声明为业余个人项目。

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

- AI Agent 可多轮自主规划并执行 shell 命令，带分级执行确认模式
- 内置 MCP Server，允许外部 AI agent 在已保存连接上执行命令与传文件
- 支持 40+ 协议：终端、文件传输、远程桌面、数据库（50+）、Kubernetes/容器
- 五模式加密云同步（Git/WebDAV/SFTP/S3/SMB）与 12 语言界面

## 适用场景

- 用一个工具统一管理服务器 SSH 连接、文件传输与远程桌面
- 在终端里让 AI Agent 代为执行多轮运维命令
- 浏览和管理 Kubernetes 集群与 Docker/Podman 容器
- 通过自然语言查询数据库并编辑数据行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 40+ protocols
> L40: Autonomous AI Agent that independently plans and executes multi-turn shell commands directly in your terminal.
> L229: This is a personal hobby project maintained in the author's spare time, with no commercialization or sponsorship p

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1288 --> 1522
    line [1307, 1324, 1353, 1364, 1367, 1374, 1384, 1399, 1405, 1408, 1412, 1419, 1424, 1426, 1432, 1436, 1443, 1452, 1460, 1465, 1468, 1476, 1483, 1488, 1503]
```

2026-12-01 1,307 → 2026-12-31 1,503（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `f9c64612c686` · [字段定义](../../DATASET.md)*
