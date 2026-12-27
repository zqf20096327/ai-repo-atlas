# StaysUp/agentbus-cockpit

⭐ 39 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/StaysUp/agentbus-cockpit) · [官网](https://agentbus.art) · 组织维护

**自托管浏览器驾驶舱：查看 Agent 会话、每轮模型调用与费用**

面向 AgentBus 的参考 Web 界面：展示 agent 会话列表、每轮对话（turn）、每次模型调用及其费用，仅通过公开的 AgentBus API 读取数据，故界面所见的任何内容程序亦可读取。产品随 AgentBus 发行（agentbus up 即可访问），本仓库面向开发该驾驶舱本身，提供 Vite 开发服务器流程。功能包括 agent 配置（harness、模型、密钥）、多机管理、API 密钥权限行、模型密钥保管与轮次级调用详情查看。许可为免费使用但禁售为竞品，每次发布两年后转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话→轮次→模型调用三层视图，含每次调用的费用
- 仅用公开 AgentBus API 读取，数据可被程序复用
- 支持 Claude Code、Codex、Antigravity 等 harness 的 agent 配置
- 多机管理与 API 密钥权限行（key scopes）展示

## 适用场景

- 观察 agent 会话中每轮模型调用的结果、事件与费用
- 在一个界面里向不同 agent 发消息并组织多轮对话
- 集中管理各 agent 的模型密钥与访问范围

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: It shows your agents' sessions, every turn, every model call and its cost. It uses only the public
> L21: This repository is for working on the cockpit itself, with its dev server.
> L67: - **An agent is a saved setup**: a harness (Claude Code, Codex or Antigravity), how it reaches a

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus-cockpit 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 17 --> 41
    line [19, 20, 21, 22, 25, 26, 27, 28, 29, 30, 33, 38, 39, 39]
```

2026-11-28 19 → 2026-12-27 39（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `537f143254f7` · [字段定义](../../DATASET.md)*
