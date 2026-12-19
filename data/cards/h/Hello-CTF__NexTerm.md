# Hello-CTF/NexTerm

⭐ 67 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Hello-CTF/NexTerm) · [官网](https://nexterm.work) · 组织维护 · 中文 README

**自托管一体化终端工作台：SSH、容器、数据库与 AI 助手集中管理**

可单机使用或自托管服务端的运维工作台，把 SSH、远程桌面、文件传输、Docker、MySQL/PostgreSQL/Redis、Kubernetes 与 AI 助手放进同一界面。核心机制包括持久终端（断网后接管并补回输出）、限时分享链接、加密历史回放、MCP 服务器把工具开放给 Claude Code 等客户端。AI 写操作需用户确认，同步非端到端加密。桌面与 Android 提供安装包，Linux 服务端经脚本部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久终端：断网或关闭 App 后可从任意设备接管并补回输出
- AI 助手读取终端、文件、容器与集群排查问题，写操作需确认，并可通过 MCP 开放给 Claude Code 等客户端
- k9s 风格 Kubernetes 管理与跨集群搜索、Helm release 操作
- 支持从 Termius、PuTTY、MobaXterm 等导入主机配置

## 适用场景

- 在桌面、手机和浏览器之间同步管理多台服务器
- 用 AI 助手协助排查终端、容器和集群问题
- 生成限时只读链接把终端会话分享给同事回放
- 自托管多用户服务端并保留审计日志

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: NexTerm 把 SSH、远程桌面、文件、容器、数据库、Kubernetes 和 AI 助手放进同一个工作台。可以单机使用，也可以自托管服务端，在桌面、手机和浏览器之间同步。
> L23: - **AI 助手**：读取终端、文件、容器和集群排查问题，写操作经你确认；也可以通过 MCP 服务器把这些工具开放给 Claude Code 等客户端

## 星数曲线

```mermaid
xychart-beta
    title "Hello-CTF/NexTerm 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 65 --> 69
    line [66, 67, 68, 67, 67]
```

2026-11-20 66 → 2026-12-19 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `aaa298806c26` · [字段定义](../../DATASET.md)*
