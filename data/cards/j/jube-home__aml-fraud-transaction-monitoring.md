# jube-home/aml-fraud-transaction-monitoring

⭐ 122 · C# · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/jube-home/aml-fraud-transaction-monitoring) · [官网](https://www.jube.io) · 组织维护

**反洗钱与欺诈实时交易监控平台，AI agent 代为查询操作**

Jube 是开源的实时 AML（反洗钱）与欺诈交易监控平台，底层平台提供混合检测（规则、速度与制裁名单，叠加监督/无监督机器学习）、可解释 ML、案例管理与可由合规人员编辑的规则构建器，云原生、多租户、水平可扩展。上层以 Jooby 为入口：由 150+ 个 Joobrik agent 组成，用自然语言提问即可代为完成查询，每一步展示并被平台验证。默认通过 Docker Compose 从源码构建单节点评估环境，生产形态为 HAProxy+Patroni+Redis Sentinel 的 Swarm 集群。许可证 AGPLv3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检测：规则、速度与制裁名单 + 监督与无监督 ML，结果可解释
- Ask Jooby：150+ agent、700+ 平台函数，自然语言操作并逐步展示
- 案例管理与合规人员可编辑的规则构建器
- 生产部署为基于 Docker Swarm 的高可用集群，支持在线逐节点更新

## 适用场景

- 对实时交易流做反洗钱与欺诈监控
- 合规团队用自然语言查询并追踪监管可循的处置过程
- 在自有基础设施上部署多租户交易监控平台

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Ask Jooby.** No menu to learn, no query language, no ticket to raise. Type the question the way you'd ask a colle
> L16: on it, and all of it is in the open: explainable ML, hybrid detection (rules, velocity and sanctions, plus supervis

## 星数曲线

```mermaid
xychart-beta
    title "jube-home/aml-fraud-transaction-monitoring 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-23", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 117 --> 124
    line [118, 119, 120, 121, 123, 122, 122]
```

2026-12-03 118 → 2027-01-02 122（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `48dec714311a` · [字段定义](../../DATASET.md)*
