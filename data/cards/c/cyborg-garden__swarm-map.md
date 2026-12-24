# cyborg-garden/swarm-map

⭐ 29 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/cyborg-garden/swarm-map) · [官网](https://nimbleco.ai) · 组织维护

**自托管仪表盘：为团队统一管理与编排多类 agent 运行时**

面向需要为多人运行多个聊天 agent 的团队，Swarm Map 提供单一控制面：部署 agent、分配模型密钥、接入聊天房间并设置监听规则。支持两类 agent——每 agent 一个 Docker 容器的 Hermes 路径，与守护进程在 agent 之外持有密钥和规则的门控 agent。提供模型级联回退、每 agent 日/月支出上限、AES-256-GCM 密钥加密、审计日志、房间内工具审批流程与 REST API。未声明的限制包括门控 agent 仅在 Discord 上运行且密封性只在单一机器上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两类 agent 运行时统一控制面：Hermes 容器与门控（door）agent
- 模型级联：主模型失败后按序回退，级联可保存复用
- 每 agent 日支出/轮次上限与月预算，达到即拒绝模型调用
- 密钥 AES-256-GCM 加密存储，附审计日志与 REST API

## 适用场景

- 为团队成员统一部署和管理多个聊天 agent
- 需要按房间配置监听规则与工具审批的团队协作场景
- 对 agent 支出设置上限并查看用量与成本

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Swarm Map is a self-hosted dashboard for running a fleet of chat agents for a team.
> L9: It is for people who run more than one agent for more than one person, and want the rules in one place.

## 星数曲线

```mermaid
xychart-beta
    title "cyborg-garden/swarm-map 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-25 29 → 2026-12-24 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4c9caf20dfae` · [字段定义](../../DATASET.md)*
