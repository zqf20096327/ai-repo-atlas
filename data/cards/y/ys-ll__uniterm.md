# ys-ll/uniterm

⭐ 1,476 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**内置 AI Agent 的一体化终端：SSH/RDP/数据库/K8s 多协议管理**

基于 Wails v3（Go 后端 + Vue 3 前端）的跨平台终端应用，提供 SSH/Telnet/Mosh/串口等终端、SFTP/SCP/S3 等文件传输、RDP/VNC/SPICE 远程桌面、50+ 数据库客户端、Kubernetes 与容器管理及服务器监控，共 40+ 协议。AI 部分：可在终端中自主规划并多轮执行 shell 命令的 Agent（Anthropic/OpenAI 兼容 API）、四种执行管控模式、内置 MCP 服务器供外部 AI agent 在已保存连接上执行命令、可复用技能工作流与 AI 智能补全。提供 Windows/macOS/Linux/Android 预编译包与 Docker 多租户 Web 部署。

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

- 自主 AI Agent 在终端内多轮规划并执行 shell 命令，四种监督模式可控
- 内置 MCP 服务器，允许外部 AI agent 在已保存连接上执行命令与传文件，凭据不出应用
- 40+ 协议：SSH/SFTP/RDP/VNC/串口、50+ 数据库、K8s/Docker/Podman/nerdctl 管理
- Windows/macOS/Linux/Android 预编译包与 Docker Web 多租户部署

## 适用场景

- 用一个客户端统一管理服务器 SSH 连接、文件传输与远程桌面
- 让 AI Agent 在终端中代为执行多步运维命令
- 浏览和管理 Kubernetes 集群资源、Pod 日志与容器镜像
- 通过自然语言查询数据库并编辑数据行

## 场景标签

`编码 Agent` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 40+ protocols
> L42: - **Autonomous AI Agent** — The AI Agent can plan, execute, observe results, and iterate across multiple rounds of 
> L29: Remote terminal, local & serial terminal, file transfer, remote desktop, database, containers, and server monitor —

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1271 --> 1494
    line [1289, 1292, 1295, 1307, 1324, 1353, 1364, 1367, 1374, 1384, 1399, 1405, 1408, 1412, 1419, 1424, 1426, 1432, 1436, 1443, 1452, 1460, 1465, 1468, 1476]
```

2026-11-27 1,289 → 2026-12-26 1,476（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `280704a6e3ab` · [字段定义](../../DATASET.md)*
