# imMamdouhaboammar/marketing-council-pack

⭐ 15 · Python · MIT · 推送 2026-09-04 · [GitHub](https://github.com/imMamdouhaboammar/marketing-council-pack) · [官网](https://prepilot.cloud) · 个人维护

**面向多 Agent 宿主的营销策略技能包：路由、诊断、证据把关**

一个跨 Agent 宿主（ChatGPT、Codex、Claude Code 等 Agent Skills 宿主）的营销策略插件包，含 29 个 Agent Skills（28 个专注技能 + 1 个 Council 路由）、24 个专家角色定义与 46 条应用理论。核心机制为三层路由：技能路由决定请求归属，动态 DAG 路由处理跨技能依赖任务，神经路由在归属明确后排序相关理论、专家与制衡角色。决策纪律要求将结论区分为 FACT/EVIDENCE/INFERENCE 等证据状态，并设有证据质询门槛。通过 skills CLI 与插件市场安装。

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

- 三层路由架构：技能路由、动态 DAG 路由、神经路由分工明确
- 29 个 Agent Skills 覆盖市场诊断、定位、定价、增长衡量等营销职能
- 决策纪律：FACT/EVIDENCE/ASSUMPTION 等六类证据状态划分
- 提供 skill_router.py 等确定性 Python 脚本，可独立运行路由

## 适用场景

- 为 ChatGPT/Claude Code 安装营销策略技能集
- 让 Agent 在给出战术前先做市场诊断与路由
- 为跨职能营销决策构建带依赖顺序的技能执行链
- 用证据门槛约束 Agent 输出中的臆测性结论

## 场景标签

`多智能体` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: Marketing Council is a cross-agent marketing strategy plugin for ChatGPT, Codex, Claude Code, and compatible Agent 
> L16: It uses three routing layers that should not be confused
> L220: npx skills add imMamdouhaboammar/marketing-council-pack --all -y

## 星数曲线

```mermaid
xychart-beta
    title "imMamdouhaboammar/marketing-council-pack 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 14, 15, 15]
```

2026-12-04 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a70b1c3846c0` · [字段定义](../../DATASET.md)*
