# Hello-CTF/NexTerm

⭐ 67 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Hello-CTF/NexTerm) · [官网](https://nexterm.work) · 组织维护 · 中文 README

**给运维者的自托管一体化终端工作台，集成 SSH 与 AI 助手**

一个可自托管的服务器管理工作台，把 SSH、WinRM、远程桌面、SFTP 文件、Docker、数据库、Kubernetes 与 AI 助手整合在同一界面，支持桌面、手机和浏览器多端同步。AI 部分包括读取终端/文件/容器/集群做排查的助手（写操作需确认）、语音输入，以及通过 MCP 服务器把工具开放给 Claude Code 等客户端。提供 Windows/macOS/Linux/Android 安装包，服务端通过脚本部署；同步非端到端加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久终端：断网/关 App 后继续运行并补回输出，可跨设备接管
- AI 助手读取终端、文件、容器与集群排查问题，写操作需确认
- 支持 MCP 服务器，把工具开放给 Claude Code 等客户端
- 可从 Termius、PuTTY、Xshell 等导入主机配置

## 适用场景

- 统一管理多台服务器的 SSH、Docker 与数据库连接
- 自托管服务端在多设备间同步终端与凭据
- 用 AI 助手协助排查终端与集群问题
- 分享只读终端预览与加密回放链接

## 场景标签

 · 领域:开发运维/终端工具

## 证据(README 行号)

> L16: NexTerm 把 SSH、远程桌面、文件、容器、数据库、Kubernetes 和 AI 助手放进同一个工作台。可以单机使用，也可以自托管服务端，在桌面、手机和浏览器之间同步。
> L23: - **AI 助手**：读取终端、文件、容器和集群排查问题，写操作经你确认；也可以通过 MCP 服务器把这些工具开放给 Claude Code 等客户端
> L25: - **日常运维**：远程文件编辑与预览、Docker、MySQL / PostgreSQL / Redis、端口转发、主机监控、服务与日志

## 星数曲线

```mermaid
xychart-beta
    title "Hello-CTF/NexTerm 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 67, 67]
```

2026-11-23 66 → 2026-12-22 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e2f157da7f83` · [字段定义](../../DATASET.md)*
