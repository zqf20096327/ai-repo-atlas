# cuihuan/awesome-ai-gateway

⭐ 173 · Python · CC0-1.0 · 推送 2026-12-27 · [GitHub](https://github.com/cuihuan/awesome-ai-gateway) · [官网](https://cuihuan.github.io/awesome-ai-gateway/) · 个人维护 · 中文 README

**305+ AI/LLM 网关选型决策指南与成本基准清单**

面向需要在多条 LLM 接入路径间做选择的工程师：以决策树组织 305+ 网关（托管型与自托管开源型），按路由、成本、可观测、合规、缓存、K8s、MCP 等需求分支推荐，并提供可复现的成本基准脚本、数据留存与 SSO 矩阵、网关原理手册（9 章）与 MCP 网关追踪。所有数字由单元测试脚本计算并附日期证据，声明无厂商赞助与推广链接，采用 CC0 许可，含英文与简体中文版本。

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

- 按需求分支的 305+ 网关决策树（托管/自托管）
- 可复现成本基准：单元测试脚本 + 日期化证据
- 数据留存与 SSO 对比矩阵、MCP/agent 网关追踪
- 9 章网关工作原理与故障模式手册（HANDBOOK.md）

## 适用场景

- 我要在自托管与托管网关之间选一个接入多模型
- 我想估算不同模型写同一份报告的成本差异
- 我需要评估网关对 Claude Code/Codex 等编程代理的兼容性
- 我想了解网关的提示词缓存、故障转移与计费机制

## 场景标签

`精选清单` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: > **Pick one in ~10 seconds, understand why, and check every number yourself.** A decision tree over 305+ gateways, 
> L24: ## Which gateway should I use
> L59: > **Why this matters:** the same task can cost **up to ~55× more** depending on the model behind your gateway (2026

## 星数曲线

```mermaid
xychart-beta
    title "cuihuan/awesome-ai-gateway 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26", "2026-12-28"]
    y-axis "stars" 161 --> 174
    line [162, 163, 164, 165, 168, 169, 170, 171, 172, 173, 173]
```

2026-11-29 162 → 2026-12-28 173（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e4d899b260e4` · [字段定义](../../DATASET.md)*
