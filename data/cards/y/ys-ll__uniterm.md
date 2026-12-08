# ys-ll/uniterm

⭐ 1,384 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**给运维/开发者的内置 AI Agent 的多协议终端**

跨平台终端工具，覆盖远程终端（SSH/Telnet/Mosh/Serial）、文件传输（SFTP/SCP/FTP/SMB/WebDAV/S3）、远程桌面（RDP/VNC/SPICE/X11）、30+ 数据库客户端、Kubernetes 与容器管理及服务器监控。内置 AI Agent 可在终端中自主规划并多轮执行 shell 命令，支持 Anthropic/OpenAI 兼容 API，提供执行权限分级、MCP Server 与技能工作流。桌面版覆盖 Windows/macOS/Linux/Android，另有 Docker Web 多租户部署；去除 AI 功能后终端与远程管理功能仍可独立使用。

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

- 30+ 协议：SSH/SFTP/RDP/VNC/串口/数据库/Kubernetes/容器
- 自主 AI Agent 多轮执行 shell 命令，可配执行权限分级（Bypass/危险命令确认等）
- 内置 MCP Server，外部 AI 代理可在已保存连接上执行命令与传文件且凭证不出应用
- 加密云同步（Git/WebDAV/SFTP/S3/SMB）与 11 语言界面

## 适用场景

- 用一个工具统一管理服务器 SSH 连接与文件传输
- 在终端里让 AI Agent 代为排查和执行命令行任务
- 浏览管理 Kubernetes 集群资源与 Pod 日志
- 连接多种数据库并用自然语言查询数据

## 场景标签

`编码 Agent` `AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 30+ protocols
> L29: Remote terminal, local & serial terminal, file transfer, remote desktop, database, containers, and server monitor —
> L40: Autonomous AI Agent that independently plans and executes multi-turn shell commands directly in your terminal.
> L42: - **Autonomous AI Agent** — The AI Agent can plan, execute, observe results, and iterate across multiple rounds of 

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1075 --> 1401
    line [1102, 1137, 1155, 1170, 1175, 1178, 1181, 1189, 1202, 1219, 1227, 1230, 1239, 1248, 1264, 1282, 1289, 1292, 1295, 1307, 1324, 1353, 1364, 1367, 1374, 1374]
```

2026-11-08 1,102 → 2026-12-08 1,374（+272）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ab84f26947f0` · [字段定义](../../DATASET.md)*
