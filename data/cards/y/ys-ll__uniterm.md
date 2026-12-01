# ys-ll/uniterm

⭐ 1,307 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/ys-ll/uniterm) · [官网](https://uniterm.net) · 个人维护 · 中文 README

**覆盖30+协议的一体化终端，内置自主执行命令的 AI Agent**

基于 Wails v3 + Go + Vue 3 的跨平台终端工具，覆盖 SSH/Telnet/Mosh、SFTP/SCP/WebDAV 等文件传输、RDP/VNC/SPICE 远程桌面、30+ 数据库客户端以及 Kubernetes/Docker/Podman 容器管理。内置 AI Agent 支持多轮自主规划并执行 shell 命令，通过 Anthropic/OpenAI 兼容 API 接入模型，提供四种执行管控模式；另内置 MCP Server 供外部 AI agent 操作已保存连接。提供 Windows/macOS/Linux/Android 安装包及 Docker 多租户部署。作者声明为业余个人项目，无商业化计划。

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

- AI Agent 在终端内多轮自主规划执行命令，四种人工管控模式
- 内置 MCP Server，外部 AI agent 可操作已保存连接且凭据不出应用
- 30+ 协议覆盖：终端、文件传输、远程桌面、数据库、容器
- 五种加密云同步方式（Git/WebDAV/SFTP/S3/SMB）

## 适用场景

- 用一个工具统一管理服务器 SSH、文件传输与远程桌面
- 让 AI Agent 在终端里自动执行多步运维命令
- 以自然语言查询数据库并编辑数据行
- 在浏览器中通过 Docker 多租户方式使用终端

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  All-in-one terminal covering 30+ protocols — SSH, RDP, SFTP, databases, Kubernetes and more With a built-in AI Agen
> L42: - **Autonomous AI Agent** — The AI Agent can plan, execute, observe results, and iterate across multiple rounds of 
> L223: This is a personal hobby project maintained in the author's spare time, with no commercialization or sponsorship p

## 星数曲线

```mermaid
xychart-beta
    title "ys-ll/uniterm 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 876 --> 1346
    line [966, 975, 982, 988, 991, 915, 1102, 1137, 1155, 1170, 1175, 1178, 1181, 1189, 1202, 1219, 1227, 1230, 1239, 1248, 1264, 1282, 1289, 1292, 1295, 1307, 1307]
```

2026-10-29 966 → 2026-12-01 1,307（+341）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `fff956f46587` · [字段定义](../../DATASET.md)*
