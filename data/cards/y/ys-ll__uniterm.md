# ys-ll/uniterm

⭐ 1,443 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**内置 AI Agent 的全能终端：SSH/SFTP/RDP/VNC/K8s/数据库一端管理**

基于 Go + Wails v3 + Vue 3 的跨平台终端工具，提供 30+ 协议的远程接入：终端（SSH/Telnet/Mosh/串口）、文件传输（SFTP/SMB/WebDAV/S3 等）、远程桌面（RDP/VNC/SPICE）、30+ 数据库客户端、Kubernetes 与容器管理，以及实时服务器监控。AI 部分为可自主规划多轮 shell 命令的 Agent，通过 Anthropic/OpenAI 兼容 API 接入模型，内置 MCP 服务器可让外部 Agent 操作已保存的连接。提供 Windows/macOS/Linux/Android 安装包与 Docker 多租户部署。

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

- 30+ 协议覆盖终端、文件传输、远程桌面、数据库与容器管理
- 自主 AI Agent 多轮执行 shell 命令，支持四种执行管控模式
- 内置 MCP 服务器，外部 Agent 可经其操作已保存连接且凭据不出应用
- 加密云同步（Git/WebDAV/SFTP/S3/SMB）与 12 语言界面

## 适用场景

- 用一个工具管理服务器 SSH 连接、文件传输与远程桌面
- 通过自然语言让 AI Agent 在终端中代为执行运维命令
- 浏览与管理 Kubernetes 集群和 Docker 容器资源
- 用 AI 自然语言查询 MySQL/Redis/MongoDB 等数据库

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 30+ protocols
> L40: Autonomous AI Agent that independently plans and executes multi-turn shell commands directly in your terminal.
> L224: This is a personal hobby project maintained in the author's spare time, with no commercialization or sponsorship p

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1219 --> 1463
    line [1239, 1248, 1264, 1282, 1289, 1292, 1295, 1307, 1324, 1353, 1364, 1367, 1374, 1384, 1399, 1405, 1408, 1412, 1419, 1424, 1426, 1432, 1436, 1443]
```

2026-11-22 1,239 → 2026-12-21 1,443（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b15f317da604` · [字段定义](../../DATASET.md)*
