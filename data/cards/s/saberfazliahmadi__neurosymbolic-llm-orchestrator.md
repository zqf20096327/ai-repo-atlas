# saberfazliahmadi/neurosymbolic-llm-orchestrator

⭐ 5 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/saberfazliahmadi/neurosymbolic-llm-orchestrator) · 个人维护

**面向物流与 SLA 合规的神经符号 agent 编排器**

面向德语区（DACH）供应链与物流场景的神经符号编排器：LLM 只负责把德/英自由文本解析为 Pydantic 类型化语义帧，随后的规则校验、时间线检查与工具计划全部由确定性符号引擎完成——Horn 子句证明义务、Allen 区间代数检测 SLA 冲突、HTN/A*/POP 生成无冲突工具计划、RL 路由器选择 LLM 层级，行为树串联流程并把违规案例升级给人。默认离线运行，输出含证明树与成本模型的 JSON 审计轨迹。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 解析 + Horn 规则/Allen 代数/HTN/POP 符号验证的分工架构
- RL（Q-learning/PPO）路由器按请求选择 LLM 层级
- FastAPI 零构建 XAI 控制台，支持空气隔离、双视图与审计轨迹导出
- 内置 30 个手工标注场景的离线基准测试脚本

## 适用场景

- 验证德/英物流请求在清关、冷链等规则下的合规性
- 检测多项 SLA 时间窗口组合后的传递性冲突
- 在执行工具调用前模拟并验证各种执行顺序
- 通过本地控制台向人解释每一步判定依据

## 场景标签

`强化学习` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A neuro-symbolic agent orchestrator for DACH supply-chain, logistics and SLA compliance, in German and English.** 
> L33: Every request returns a JSON audit trace containing the proof trees, the temporal network, the plan DAG, the routin
> L31: - A **reinforcement-learned router** sends each request to the cheapest LLM tier likely to handle it, and a **behav

## 星数曲线

```mermaid
xychart-beta
    title "saberfazliahmadi/neurosymbolic-llm-orchestrator 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-12 5 → 2026-12-16 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `d292ec481193` · [字段定义](../../DATASET.md)*
