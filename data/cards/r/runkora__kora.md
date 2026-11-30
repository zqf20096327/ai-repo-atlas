# runkora/kora

⭐ 103 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/runkora/kora) · [官网](https://runkora.io) · 组织维护

**在自有 Kubernetes 集群上运行与治理 agent 工厂的控制平面**

kora 是一个开源控制平面，用于在生产环境的 Kubernetes 集群上运行 agent 工厂。它不实现 agent 框架或模型路由，而是托管用户已有的 agent 运行环境（如 Claude Code、Codex、OpenCode）并对其行为进行治理：为每个 agent 提供身份、策略、凭证注入、触发器、沙箱和预算。agent 在独立沙箱中的持久化运行内工作，可由 webhook、队列、定时、API 或人工触发；出站调用被拦截并注入按需的限定范围凭证。附带 Autofix、SRE、Feature 三类工厂示例，本地可用 make up 在 k3d 集群安装体验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为每个 agent 提供独立身份与权限边界，委托型 agent 不超出启动者的权限
- 拦截出站调用并注入按需凭证，agent 本身不接触凭证
- 所有人与 agent 的动作先经策略评估再执行
- 提供 Autofix、SRE、Feature 等 agent 工厂示例编排

## 适用场景

- 在自有集群上规模化运行工程 agent 并保留审计记录
- 让 Autofix/SRE/Feature 等多角色 agent 组成流水线协作
- 统一管理多个 agent 的凭证、预算与沙箱环境

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: kora is an open source control plane for running agent factories in production. An agent on a laptop runs with its d
> L13: kora is not an agent framework, a model router, or an LLM wrapper. It runs the agent harnesses you already use, suc

## 星数曲线

```mermaid
xychart-beta
    title "runkora/kora 星数(近 17 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 19 --> 110
    line [45, 52, 54, 57, 61, 62, 26, 66, 69, 71, 72, 73, 74, 76, 78, 103, 103]
```

2026-10-28 45 → 2026-11-30 103（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `142b3a3d45c2` · [字段定义](../../DATASET.md)*
