# heymrun/heym

⭐ 1,924 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/heymrun/heym) · [官网](https://heym.run) · 组织维护

**自托管 agentic 系统运行时：编排、运行、观测并保持人工控制**

Heym 是部署在用户自有基础设施（k8s/Docker）上的自托管 agentic 运行时与平台，覆盖 Build→Orchestrate→Run→Observe→Evaluate→Control→Expose 全周期。用户可可视化组合或由 AI 生成工作流，连接模型、工具、MCP、知识库与内部系统；执行器协调子代理、并行分支与重试，记录执行历史、traces、token 与模型成本，支持人工审核检查点与 OpenTelemetry 导出。依赖 Bun、Python 3.11+、UV 与 Docker，通过 run.sh 启动 PostgreSQL、后端与前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化画布与 AI 助手创建/修订工作流，支持模板与 SKILL.md 技能
- 多代理编排：子代理与子工作流可并发执行，含重试、回退与错误路径
- 执行历史、traces、token/USD 成本观测，可导出 OpenTelemetry
- Agent 检查点暂停执行，人工决策后从保存快照恢复

## 适用场景

- 在自有基础设施上编排多代理系统并自动化业务流程
- 对生产执行加人工审核检查点与 guardrails
- 跨模型运行可重复的 prompt 评测并对比结果
- 把工作流发布为 REST/SSE/MCP 工具或聊天界面

## 场景标签

`工作流自动化` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Heym is a self-hosted runtime and platform for building, orchestrating, running, observing, evaluating, and control
> L45: **Build → Orchestrate → Run → Observe → Evaluate → Control → Expose**
> L195: **Prerequisites:** Bun, Python 3.11+, UV, and Docker. For containers, use the deployment options below. See ENVIRO

## 星数曲线

```mermaid
xychart-beta
    title "heymrun/heym 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1706 --> 2090
    line [1738, 1765, 1789, 1817, 1824, 1844, 1856, 1833, 1842, 1849, 1803, 1847, 1946, 2003, 2030, 2013, 2012, 2009, 2040, 2058, 1807, 1863, 1889, 1924]
```

2026-11-18 1,738 → 2026-12-17 1,924（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `96f3b5fd62a1` · [字段定义](../../DATASET.md)*
