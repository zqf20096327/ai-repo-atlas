# abdoufermat5/bayesian-ssh

⭐ 21 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/abdoufermat5/bayesian-ssh) · [官网](https://bssh.abdoufermat.dev) · 个人维护

**Rust 原生 SSH 会话管理器：模糊搜索连接主机并支持 AI 代理运维**

面向个人与 AI 代理的原生 Rust SSH 会话管理工具，提供 GPUI 桌面工作站与 CLI 两种形态。核心机制包括：贝叶斯/fuzzy 搜索按使用与上下文为主机排序、bastion 与云传输（ssm/iap/cloudflared/az-bastion）、托管隧道、加密 vault、会话录制回放、调度器自动化。AI 部分：内置 MCP server（28 个工具），使 Claude Code、Cursor 等代理在策略与 Landlock 沙箱约束下操作服务器，并支持实时终端交接；bssh Teams 提供端到端加密的连接共享与 Pair Ops。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模糊输入主机名即可连接，bssh why 解释排序原因
- MCP server 提供 28 个工具，命令经策略与 Landlock jail 强制执行
- 支持 Kerberos bastion、ssm/iap/cloudflared/az-bastion 云传输与 10 种 inventory provider
- 混合后量子就绪（ML-KEM-768 / ML-DSA-65）与端到端加密 Teams 共享

## 适用场景

- 管理大量 SSH 主机并通过模糊搜索快速连接
- 让 AI 代理在策略约束下执行服务器运维命令
- 团队端到端加密共享主机 vault 与协作终端

## 场景标签

 · 领域:开发运维/SSH 管理

## 证据(README 行号)

> L9: A native Rust SSH session manager and GPU-accelerated Spatial Workstation for people and AI agents. Type part of a n
> L19:  &nbsp;MCP server (28 tools, including Scheduler automation) for Claude Code, Codex, Cursor, VS Code, omp and Antig

## 星数曲线

```mermaid
xychart-beta
    title "abdoufermat5/bayesian-ssh 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2027-01-01 21 → 2027-01-02 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e063b7b2b420` · [字段定义](../../DATASET.md)*
