# ys-ll/uniterm

⭐ 1,405 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**内置 AI Agent 的多协议终端，覆盖 SSH/SFTP/RDP/K8s 等**

基于 Wails v3（Go 后端 + Vue 3 前端）的跨平台终端工具，提供远程/本地/串口终端、双栏文件传输、远程桌面、30+ 数据库客户端和容器管理，并带服务器实时监控。AI 部分：侧边栏 Agent 可多轮规划并直接在当前终端标签执行 shell 命令，支持 Anthropic/OpenAI 兼容 API 自行配置接入；内置 MCP Server 允许外部 AI 工具通过已保存连接执行命令（凭据不出应用）；支持技能工作流与 AI 智能补全。提供 Windows/macOS/Linux/Android/Docker 多端安装，无代码签名证书可能导致杀软误报。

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

- 自主多轮执行 shell 命令的终端内 AI Agent，四种人工监督级别
- 内置 MCP Server，外部 AI 工具可在已保存连接上执行命令与传文件
- 30+ 数据库客户端支持 AI 自然语言查询
- 覆盖 SSH/SFTP/RDP/VNC/Kubernetes/Docker 等 30+ 协议

## 适用场景

- 用一站式终端管理服务器 SSH/SFTP 与远程桌面连接
- 让 AI Agent 在终端里多轮执行运维命令并观察结果
- 用 AI 自然语言查询 MySQL/Redis/Elasticsearch 等数据
- 通过浏览器多租户 Docker 部署给团队提供隔离终端工作区

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  The All-in-One Terminal with a Built-in AI Agent SSH, SFTP, RDP, VNC, serial, databases, Kubernetes — 30+ protocols
> L42: - **Autonomous AI Agent** — The AI Agent can plan, execute, observe results, and iterate across multiple rounds of 
> L29: Remote terminal, local & serial terminal, file transfer, remote desktop, database, containers, and server monitor —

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `496a084b6284` · [字段定义](../../DATASET.md)*
