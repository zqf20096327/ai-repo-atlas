# elsoul/erpc-cli

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/elsoul/erpc-cli) · [官网](https://erpc.global) · 组织维护

**给开发者和 AI Agent 用的 18 条链多链 RPC 节点管理 CLI**

单一命令行工具：在 18 条链上部署与管理 RPC 节点和验证节点（init/deploy/status/destroy 等统一动词），通过 SSH 登录服务器执行安装、快照同步与 nftables 防火墙配置；密钥经 1Password 或 OS keychain 管理，worker 应用的钱包密钥仅驻内存。附带 erpc ai 终端对话助手，可在执行前请求确认并复用会话记忆；经 erpc skills 可将同样知识提供给 Claude Code 等 agent。项目处于 pre-release，多数链的验收仍在进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 18 条链统一动词的 RPC 节点/验证节点全生命周期管理
- erpc ai 终端对话助手，花钱与改服务器的操作默认先确认
- 密钥体系：1Password 库存/备份 + OS keychain + 仅驻内存的 worker 密钥
- RPC 调用、x402 按次付费与本地 webhook 事件订阅

## 适用场景

- 从命令行或对话方式在多链上部署 RPC 节点与验证节点
- 通过 agent skills 让 Claude Code 等代为操作链上节点
- 为交易机器人或 Web3 应用调用 Solana/Ethereum 主网 RPC 并订阅事件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Run RPC nodes across 18 chains, validators on supported networks, and your own
> L9: them in scripts, or work with ERPC AI in your terminal.
> L233: ## `erpc ai`: just ask

## 星数曲线

```mermaid
xychart-beta
    title "elsoul/erpc-cli 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d68d823782ff` · [字段定义](../../DATASET.md)*
