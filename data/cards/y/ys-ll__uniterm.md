# ys-ll/uniterm

⭐ 1,424 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**内置 AI Agent 的一体化终端：SSH/SFTP/RDP/数据库/K8s 等 30+ 协议**

基于 Wails v3（Go + Vue 3）的跨平台远程管理终端，覆盖终端、文件传输、远程桌面、数据库客户端、容器/Kubernetes 管理与服务器监控。AI 部分：内置于终端的自主 Agent 可多轮规划并执行 shell 命令，侧边栏对话接入 Anthropic/OpenAI 兼容 API；执行权限分四级可调；内置 MCP Server 供外部 AI 工具（Claude Code 等）在已保存连接上执行命令与传文件且凭据不出应用；支持技能工作流与实时智能补全。提供 Windows/macOS/Linux/Android 预编译包、多包管理器安装及 Docker Web 多租户部署。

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

- 自主 AI Agent 多轮规划执行 shell 命令，权限分级（Bypass 到全部确认）
- 内置 MCP Server，外部 AI agent 可操作已保存连接且凭据不出应用
- 30+ 数据库接入，支持 AI 自然语言查询与数据编辑
- 跨平台预编译包 + Docker Web 多租户部署，加密云同步五种方式

## 适用场景

- 用一个客户端统一管理服务器 SSH、SFTP、远程桌面和数据库连接
- 在终端里让 AI Agent 代为排查问题、执行多步命令
- 通过 Web 端给团队成员每人一个隔离的工作区
- 管理 Kubernetes 集群资源、Pod 日志与容器镜像

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 30+ protocols
> L40: Autonomous AI Agent that independently plans and executes multi-turn shell commands directly in your terminal.
> L42: - **Autonomous AI Agent** — The AI Agent can plan, execute, observe results, and iterate across multiple rounds of 

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1166 --> 1447
    line [1189, 1202, 1219, 1227, 1230, 1239, 1248, 1264, 1282, 1289, 1292, 1295, 1307, 1324, 1353, 1364, 1367, 1374, 1384, 1399, 1405, 1408, 1412, 1419, 1424]
```

2026-11-17 1,189 → 2026-12-16 1,424（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `806ecdb987cb` · [字段定义](../../DATASET.md)*
