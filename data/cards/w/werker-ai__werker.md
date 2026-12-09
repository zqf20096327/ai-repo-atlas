# werker-ai/werker

⭐ 4 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/werker-ai/werker) · [官网](https://werker.cloud) · 组织维护

**描述任务即可生成 agent 团队并在沙箱中运行的开源编排平台**

用户以自然语言描述任务，Werker 将其转化为多个 AI agent 与对应工作流并运行；agent 在沙箱（gVisor）内执行代码与产出文件，而非仅调用 API。核心机制是 factory：由 lead 与 specialists 组成的持久化 agent 团队（最多四组），在房间内由 lead 分派任务、成员互相协作，运行记录、文件与成本统一归集。MIT 开源，自托管版本可用，托管云版计划中。文档在仓库内 apps/site 目录下，可经 CLI 本地阅读。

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

- 自然语言描述任务，自动构建 agents 与工作流
- agent 沙箱内运行代码并产出文件
- factory 机制：lead + specialists 的多团队编排（最多四队）
- 运行记录、文件与成本按团队归集

## 适用场景

- 用一句话描述目标，让平台自动搭建并执行 agent 工作流
- 组建带 lead 与专员的常驻 agent 团队协作完成任务
- 自托管部署并统一追踪各团队的运行成本

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Werker lets you describe a task and have it turned into AI agents and
> L13: Werker also orchestrates factories: a saved team of agents with a lead

## 星数曲线

```mermaid
xychart-beta
    title "werker-ai/werker 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-09 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `749fa20d7b11` · [字段定义](../../DATASET.md)*
