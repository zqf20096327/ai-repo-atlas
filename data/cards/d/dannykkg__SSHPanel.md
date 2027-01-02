# dannykkg/SSHPanel

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/dannykkg/SSHPanel) · [官网](https://sshpanel.cc/en/) · 个人维护 · 中文 README

**面向开发者/运维的本地加密 SSH 服务器管理面板，带 AI Agent 零泄露网关**

基于 Wails（Go + Node.js）构建的非 Electron 原生 SSH 客户端，按服务器上运行的服务（Nginx、PM2、Systemd、Git、Docker 等）组织管理，无需在服务器侧安装 agent。所有凭据存于本地加密 Vault（Argon2id + AES-256-GCM），15 分钟无操作自动锁定。提供 SFTP 文件管理、Nginx 块编辑、数据库客户端、Docker 管理与自托管加密中继。AI 部分为 sp CLI 网关：让 Claude Code、Cursor 等编码 agent 通过人工审批、短时效 socket 执行 ssh/scp 而不暴露凭据。macOS 提供安装包，Windows 为实验性构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地加密 Vault（Argon2id + AES-256-GCM），与 ~/.ssh 及系统钥匙串解耦
- sp CLI 零泄露网关：AI agent 经人工审批的短时效 socket（15 秒 TTL）连接主机
- 按服务分组的跨主机工作台与一键操作，零服务器端 agent
- 端到端加密自托管中继，无公网 IP 也可访问内网机器

## 适用场景

- 按项目分组管理多台服务器上的 Nginx/PM2/Systemd 服务
- 让 Claude Code 等 AI 编码代理安全地 SSH 到服务器而不暴露密钥
- 通过 SFTP 与内置 Nginx 编辑器做日常运维
- 经自托管中继访问家庭 NAS 或办公内网机器

## 场景标签

 · 领域:开发运维工具/服务器管理

## 证据(README 行号)

> L7: A native, local-first visual server workbench, encrypted SSH Vault, and zero-leak AI Agent gateway for **macOS** *(w
> L22: At the same time, it keeps all passwords, SSH private keys, and Git tokens inside a standalone encrypted local Vaul
> L28: - **AI Agent Zero-Leak Gateway (`sp` CLI)** — Let AI agents connect to approved hosts via `sp ssh`, `sp scp`, or `r

## 星数曲线

```mermaid
xychart-beta
    title "dannykkg/SSHPanel 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e150ccb889f0` · [字段定义](../../DATASET.md)*
