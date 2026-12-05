# guy915/open-co-scientist

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/guy915/open-co-scientist) · [官网](https://open-coscientist.com) · 个人维护

**面向科研人员的多智能体假设生成研究工具**

开源复刻 Google AI co-scientist 智能体设计的独立实现：用户描述研究目标后，系统检索文献、起草竞争性假设、进行事实核查与 Elo 辩论锦标赛排序并演化最强想法，输出带排序假设、机制解释、提议实验与来源引用的报告。由 supervisor 协调六个 agent，配合确定性策略执行预算与收敛控制；任务持久化，支持中断恢复。托管服务运行在免费 OpenRouter 路由上，速度较慢且受每日额度限制；单进程 SQLite 架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- supervisor 协调六 agent（生成/反思/排序/演化/邻近/元评审）
- 假设带 [C*] 来源引用并标记撤稿论文
- 内置 MCP 服务器接入 PubMed、OpenAlex、arXiv、UniProt 等文献与数据库工具
- 运行中可添加约束、提问并附加自有文档

## 适用场景

- 针对药物重定位等问题生成文献支撑的研究假设
- 为机制研究规划提议实验并核对来源
- 对候选假设做多轮辩论排序

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open multi-agent research partner that turns a research goal into ranked, literature-grounded hypotheses.
> L49: |**Cooperating agents**|Six agents under a supervisor: generation, reflection, ranking, evolution, proximity and me

## 星数曲线

```mermaid
xychart-beta
    title "guy915/open-co-scientist 星数(近 3 点)"
    x-axis ["2026-11-16", "2026-12-04", "2026-12-05"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-16 14 → 2026-12-05 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f11482508178` · [字段定义](../../DATASET.md)*
