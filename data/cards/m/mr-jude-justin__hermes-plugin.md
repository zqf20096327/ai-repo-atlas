# mr-jude-justin/hermes-plugin

⭐ 3 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/mr-jude-justin/hermes-plugin) · 个人维护

**Hermes Agent 插件：任务运行前估算成本，超预算时停下请求确认**

为 Hermes Agent 开发的成本预算插件：任务启动前基于模型定价（来自 models.dev 的 USD 价格）粗略估算费用，运行中通过 hooks 监控成本账本，当任务将超出用户设定的预算时暂停并请求确认。面向按 token 计费的 API-key 用户，不支持 Claude Pro/Max 等 OAuth 订阅登录。由 Nous Research 的 Hermes Agent Plugin Hackathon 项目产出，安装与配置说明在 plugin/README.md。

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

- 任务运行前输出成本预估
- 运行中成本账本追踪与超预算自动暂停
- 定价数据来自 models.dev 的 USD 价格

## 适用场景

- 给 Agent 任务设预算上限，超支前自动暂停
- 按 token 计费场景下预估任务花费

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A Hermes Agent plugin that tells you roughly what a task will cost before it starts, and stops to ask when a running
> L12:  - `harness/`: hooks, cost ledger, budget stops, storage
> L14:  - `pricing.py`: USD prices from models.dev

## 星数曲线

```mermaid
xychart-beta
    title "mr-jude-justin/hermes-plugin 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a3e4845d5f49` · [字段定义](../../DATASET.md)*
