# lacs-project/sysknife

⭐ 376 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/lacs-project/sysknife) · [官网](https://lacs-project.github.io/sysknife/) · 组织维护

**让 AI 助手在审批与审计下安全执行 Linux 系统管理的 MCP 服务器**

SysKnife 是一个 Linux 系统管理 MCP 服务器，也可作为独立 CLI 运行。核心机制是类型化操作目录：AI 模型只输出带风险等级的 typed action，命令行由守护进程按操作定义自行构建，模型不生成 shell 字符串；执行需用户在终端出具一次性回执（receipt），所有操作写入 Ed25519 签名的防篡改审计链，rpm-ostree 原子主机失败自动回滚。提供 npx 一键安装向导，下载预编译二进制，需 Node 22+，接入 Claude Code/Cursor/Codex CLI；桌面 GUI 开发已暂停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只选 typed action，命令由守护进程构建，不经过受控 shell
- 终端出具一次性回执的审批门，AI 无法自我批准（可配 --max-risk 无人值守上限）
- Ed25519 签名审计链，sysknife_audit_verify 可验证完整性
- 安装向导 SHA-256 校验预编译二进制，无需 Rust 工具链

## 适用场景

- 在 Claude Code/Cursor 中用自然语言完成防火墙、软件包等系统管理操作
- 需要每步人工审批与可验证审计记录的服务器运维
- Fedora Atomic/rpm-ostree 主机上失败可自动回滚的变更管理
- 无人值守场景下按风险上限自动审批的自动化运维

## 场景标签

`网络安全` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  The Linux sysadmin MCP server. Plan. Approve. Audit.
> L48: The AI never supplies a command. Every action is a **typed operation** with a
> L63: ## MCP server

## 星数曲线

```mermaid
xychart-beta
    title "lacs-project/sysknife 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 159 --> 391
    line [178, 208, 221, 237, 248, 260, 274, 290, 297, 306, 308, 312, 318, 329, 338, 339, 345, 347, 350, 358, 367, 369, 372, 372]
```

2026-11-08 178 → 2026-12-08 372（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3ede467a92b8` · [字段定义](../../DATASET.md)*
