# Hello-CTF/NexTerm

⭐ 70 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hello-CTF/NexTerm) · [官网](https://nexterm.work) · 组织维护 · 中文 README

**自托管一体化终端工作台：集成 SSH、容器、数据库与 AI 助手**

可自托管的工作台，把 SSH、WinRM、远程桌面、文件传输、Docker、MySQL/PostgreSQL/Redis、Kubernetes 与 AI 助手放进同一界面；支持持久终端、命令广播、分屏、端口转发与多设备同步。桌面版覆盖 iOS/Android/Windows/macOS/Linux，服务端通过一条脚本部署于 systemd Linux，支持多用户、两步验证与审计日志。AI 助手可读取终端、文件与集群排障，写操作需确认；同步默认非端到端加密，需登录可信服务端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 助手读取终端/文件/容器/集群排查问题，写操作经用户确认
- 通过 MCP 服务器把工具开放给 Claude Code 等客户端
- 持久终端跨设备接管与加密回放链接分享
- k9s 风格 Kubernetes 标签页、多集群总览与 Helm 管理

## 适用场景

- 集中管理多台服务器的 SSH、Docker 与数据库连接
- 在手机和平板上接管桌面上的持久终端会话
- 让 AI 助手协助排查容器与集群问题
- 自托管多用户终端服务并保留审计日志

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: NexTerm 把 SSH、远程桌面、文件、容器、数据库、Kubernetes 和 AI 助手放进同一个工作台。可以单机使用，也可以自托管服务端，在桌面、手机和浏览器之间同步。
> L23: - **AI 助手**：读取终端、文件、容器和集群排查问题，写操作经你确认；也可以通过 MCP 服务器把这些工具开放给 Claude Code 等客户端

## 星数曲线

```mermaid
xychart-beta
    title "Hello-CTF/NexTerm 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 66 --> 71
    line [67, 68, 67, 68, 70, 70]
```

2026-12-03 67 → 2027-01-01 70（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dc5ae30d8f47` · [字段定义](../../DATASET.md)*
