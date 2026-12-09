# Ninthless/StackFerry

⭐ 31 · TypeScript · GPL-3.0 · 推送 2026-11-12 · [GitHub](https://github.com/Ninthless/StackFerry) · 个人维护 · 中文 README

**给编码 CLI 用户统一管理模型供应商与本地故障转移的桌面控制台**

面向使用 Codex、Claude Code、Grok、Pi 等编码 CLI 的开发者：在桌面端集中管理 provider（官方登录或自定义网关）、按 CLI 配置本地故障转移队列（127.0.0.1 回环代理加熔断）、导入 SKILL.md 技能并投影到多个 CLI、管理 MCP 服务器，以及安装/更新/卸载各 CLI 二进制。启用 provider 前自动备份并写入对应 CLI 的配置文件；退出时恢复直连。Electron 桌面应用，支持中英文界面与三平台安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一管理各编码 CLI 的 provider，写入前自动备份配置
- 每 CLI 独立故障转移队列，经回环代理转发
- SKILL.md 与 MCP 配置跨 Claude/Codex/Grok/Pi 投影
- 检测、安装、更新、卸载本地 CLI 二进制

## 适用场景

- 在自定义网关与官方登录之间切换 Codex/Claude Code 的供应商
- 为编码 CLI 配置多 provider 故障转移
- 把一套 Skills 和 MCP 服务器批量应用到多个 CLI

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: Desktop control plane for coding CLIs. It keeps providers, local failover, Skills, and MCP in one place, then write
> L38: - **Local routing.** One failover queue per CLI. A non-empty queue sends that CLI through a loopback proxy with a c

## 星数曲线

```mermaid
xychart-beta
    title "Ninthless/StackFerry 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-16", "2026-12-09"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-10 30 → 2026-12-09 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `760d207902cc` · [字段定义](../../DATASET.md)*
