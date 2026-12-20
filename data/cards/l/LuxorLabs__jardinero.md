# LuxorLabs/jardinero

⭐ 24 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/LuxorLabs/jardinero) · [官网](https://jardinero.dev) · 组织维护

**自托管常驻 AI 工程师：看日志、做工单、推进 PR**

自托管的编排器，对代码库做三类工作：定时经 Grafana/Loki 读生产日志并对有把握的错误开修复 PR；认领 Linear 工单，在隔离沙箱中实现、跑测试并迭代到验证器通过；在 PR 上应答评审、修复失败检查。每次产出都是供人评审的 PR。本体不运行模型，编排外部 agent；依赖 GitHub App、webhook 可达的公网 HTTPS、沙箱 VM 提供方与 Codex 凭证，每次运行消耗 VM 与 token 费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种工作流：日志修复、Linear 工单实现、PR 维护，均为五状态机工作流
- 每个任务在一次性隔离沙箱 VM 中运行，结果以 PR 交付
- 可从 Discord、Linear、GitHub 或仪表盘交互
- 仪表盘汇总每次运行的 Codex token 与 VM 成本

## 适用场景

- 让 AI 认领 Linear 工单并产出待评审的 PR
- 自动筛查生产日志中的真实错误并发起修复
- 在 PR 上自动回应评审意见、修复失败检查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: # Jardinero: the always-on AI engineer for your repositories
> L32: Jardinero orchestrates agents; it does not run them itself. This is what you have to have; `docs/setup.md` is how t

## 星数曲线

```mermaid
xychart-beta
    title "LuxorLabs/jardinero 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-12", "2026-12-20"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-21 23 → 2026-12-20 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `255c2db1b616` · [字段定义](../../DATASET.md)*
