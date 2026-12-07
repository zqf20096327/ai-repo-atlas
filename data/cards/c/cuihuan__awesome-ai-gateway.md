# cuihuan/awesome-ai-gateway

⭐ 164 · Python · CC0-1.0 · 推送 2026-12-06 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**面向工程师的 280+ AI 网关选型清单、手册与可复现基准**

以 awesome-list 形式组织的 AI 网关选型资料：提供 280+ 网关的决策树、按需求分类的快速推荐表、9 章讲解网关工作原理与失效模式的手册，以及由单元测试脚本计算的成本基准和独立延迟测量。声明 CC0 许可、无厂商赞助、无联盟链接，每项数字附日期与证据来源，含中英双语版本，stars 数据经 CI 每日刷新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 280+ 网关的决策树与按需求推荐表（成本/合规/K8s/MCP 等）
- 9 章手册讲解网关路由、缓存、计量、故障转移等机制
- 可复现成本基准与独立测量的网关延迟数据
- CC0 许可，声明无厂商赞助与联盟链接，证据附日期

## 适用场景

- 为我的项目选一个自托管或托管的 AI 网关
- 了解网关转发 Claude Code / Cursor 请求时的兼容性问题
- 估算不同模型下同一任务的成本差异
- 按合规要求（HIPAA/FedRAMP）筛选网关

## 场景标签

`模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 280+ gateways, 
> L20:  How this list works, in four steps: pick by requirement (routing, cost, observability, compliance, supply-chain, c
> L101: _The list tells you **which** gateway; these chapters teach you **how they work and why they fail** — same evidenc

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 134 --> 166
    line [136, 148, 154, 156, 157, 158, 157, 158, 160, 161, 162, 163, 164, 164]
```

2026-11-07 136 → 2026-12-07 164（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `b506fec75671` · [字段定义](../../DATASET.md)*
