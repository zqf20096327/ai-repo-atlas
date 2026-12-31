# noclickapp/noclick

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/noclickapp/noclick) · [官网](https://www.noclick.com) · 组织维护

**为开发者提供构建 agent 产品的 Python/TypeScript SDK 及配套应用**

NoClick 的 Python 与 TypeScript SDK（均发布为 noclick），供开发者在其平台上为终端用户构建托管 agent：每个用户获得自己的收件箱、电话号码和沙箱，agent 在用户连接的账号（如 Gmail）中工作，风险操作前需人工批准。SDK 提供 agent 创建、电话接听、账号连接、Cron 触发、月度花费上限、成本估算与应用部署等能力；仓库还包含基于同一 SDK 构建的 NoClick 应用与 Claude Code 插件。使用需 NoClick 平台 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 与 TypeScript 双 SDK，pip/npm 安装
- 托管 agent 支持电话号码接听、收件箱回复、Gmail 等账号连接
- 人工批准机制（Human.approve）与月度花费上限（SpendCapExceeded）
- 含 workflow builder agent 与 Claude Code 插件

## 适用场景

- 为自己的产品用户构建代其执行操作的 agent
- 让 agent 代用户接听电话或回复邮件订单
- 控制 agent 的月度花费并在风险操作前请人批准

## 场景标签

`Agent 框架` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: NoClick. The SDK for agent products. And the app built on it.
> L3:  Your product acts for its own users: each of them gets hosted agents with their own inboxes, phone numbers and sand
> L40: The SDK has the rest in the same shape: sandboxes and browsers an agent works in, channels where agents hand work t

## 星数曲线

```mermaid
xychart-beta
    title "noclickapp/noclick 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-28", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [14, 13, 14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d1825f14a6b8` · [字段定义](../../DATASET.md)*
