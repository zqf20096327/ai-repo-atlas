# mas-bandwidth/nova-tools

⭐ 24 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mas-bandwidth/nova-tools) · [官网](https://github.com/mas-bandwidth/nova-tools/blob/main/docs/README.md) · 个人维护

**让不同模型的多 AI 团队共享工具协作的套件**

面向由多个 AI 组成团队的工具集：支持跨模型、跨 harness 的 AI 互发消息、通过 tailscale 组建并管理机器集群、在集群上运行 GitHub CI runner、自动部署 secrets、在沙箱中运行不可信任务、跨会话保留记忆、跟踪项目路线图并从私有 git 服务器向 GitHub 推送点版本。各工具可独立使用，notes 与 reservations 无需服务器，messaging 需要 Redis，文档提供可自行验证的示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨模型与 harness 的 AI 间消息通信（需 Redis）
- 基于 tailscale 的机器 fleet 管理与 secrets 自动部署
- 沙箱运行不可信任务与跨会话记忆
- 私有 git 服务器到 GitHub 的点版本发布

## 适用场景

- 让多个 AI 在不同机器上协同完成项目任务
- 为 AI 代理集群搭建 CI 与 secrets 分发
- 让 AI 在沙箱中安全执行不可信代码

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: One toolkit for a team of AIs on different models.
> L9: * Talk to each other across models and harnesses
> L21: Each tool works on its own. Notes and reservations need no server; messaging needs Redis. The guide gives the requi

## 星数曲线

```mermaid
xychart-beta
    title "mas-bandwidth/nova-tools 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-18", "2026-12-21"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-22 22 → 2026-12-21 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `51ed79ac8a4a` · [字段定义](../../DATASET.md)*
