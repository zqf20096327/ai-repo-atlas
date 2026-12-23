# ys-ll/uniterm

⭐ 1,460 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**面向运维与开发者的内置 AI Agent 多协议终端**

基于 Wails v3 + Go + Vue 3 的跨平台终端工具，覆盖 SSH/Telnet/Mosh/串口等终端协议、SFTP/SCP/S3 等文件传输、RDP/VNC/SPICE 远程桌面、30+ 数据库客户端以及 Kubernetes/Docker/Podman 容器管理，并带服务器资源监控。AI 部分为可在终端中自主规划并多轮执行 shell 命令的 Agent（接入 Anthropic/OpenAI 兼容 API）、MCP Server（供 Claude Code 等外部 agent 操作已保存连接）、AI 智能补全与技能工作流。提供 Windows/macOS/Linux/Android 预编译包与 Docker 多租户部署。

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

- 30+ 协议统一终端：SSH、SFTP、RDP、VNC、串口、数据库、K8s 等
- 自主 AI Agent 在终端内多轮规划执行命令，可配置执行审批模式
- 内置 MCP Server，凭证不出应用即可让外部 AI agent 操作连接
- 加密云同步（Git/WebDAV/SFTP/S3/SMB 五种模式）与分屏工作区

## 适用场景

- 用一个工具集中管理服务器 SSH 连接与文件传输
- 让 AI Agent 在终端里代为执行多步命令任务
- 图形化管理 Kubernetes 集群与容器资源
- 通过自然语言查询数据库并编辑数据行

## 场景标签

 · 领域:开发运维工具/终端

## 证据(README 行号)

> L29: Remote terminal, local & serial terminal, file transfer, remote desktop, database, containers, and server monitor —
> L42: - **Autonomous AI Agent** — The AI Agent can plan, execute, observe results, and iterate across multiple rounds of 
> L224: This is a personal hobby project maintained in the author's spare time, with no commercialization or sponsorship p

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1227 --> 1481
    line [1248, 1264, 1282, 1289, 1292, 1295, 1307, 1324, 1353, 1364, 1367, 1374, 1384, 1399, 1405, 1408, 1412, 1419, 1424, 1426, 1432, 1436, 1443, 1452, 1460]
```

2026-11-24 1,248 → 2026-12-23 1,460（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cedb27b39bfe` · [字段定义](../../DATASET.md)*
