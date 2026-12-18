# ys-ll/uniterm

⭐ 1,426 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**给运维/开发者的内置 AI Agent 的多协议终端**

基于 Wails v3（Go 后端 + Vue 3 前端）构建的一体化终端工具：覆盖 SSH/Telnet/Mosh/串口等终端、SFTP/SCP/SMB 等文件传输、RDP/VNC/SPICE 远程桌面、30+ 数据库客户端、Kubernetes 与容器管理及服务器监控。内置自主 AI Agent，可在终端中多轮规划执行 shell 命令，通过 Anthropic/OpenAI 兼容 API 接入模型，提供四级执行确认模式、内置 MCP Server、技能工作流与智能补全。提供 Windows/macOS/Linux/Android 预编译包与 Docker 多租户部署。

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

- 30+ 协议覆盖：终端、文件传输、远程桌面、数据库、容器
- 自主 AI Agent 多轮执行 shell 命令，四种监督模式可调
- 内置 MCP Server，供 Claude Code 等外部 agent 操作已保存连接且凭据不出应用
- 加密云同步（Git/WebDAV/SFTP/S3/SMB）与 11 语言界面

## 适用场景

- 用一个客户端管理 SSH 服务器、数据库和 Kubernetes 集群
- 让 AI Agent 代为执行服务器排障类命令序列
- 通过浏览器多租户 Docker 部署给团队提供隔离工作区
- 从 MobaXterm/Xshell 导入已有服务器连接配置

## 场景标签

 · 领域:开发者工具/远程运维

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 30+ protocols
> L42: - **Autonomous AI Agent** — The AI Agent can plan, execute, observe results, and iterate across multiple rounds of 
> L224: This is a personal hobby project maintained in the author's spare time, with no commercialization or sponsorship p

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1199 --> 1446
    line [1219, 1227, 1230, 1239, 1248, 1264, 1282, 1289, 1292, 1295, 1307, 1324, 1353, 1364, 1367, 1374, 1384, 1399, 1405, 1408, 1412, 1419, 1424, 1426, 1426]
```

2026-11-19 1,219 → 2026-12-18 1,426（+207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `55a5d1a9bd00` · [字段定义](../../DATASET.md)*
