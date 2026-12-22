# whiteducksoftware/flock

⭐ 130 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/whiteducksoftware/flock) · [官网](https://whiteducksoftware.github.io/flock/) · 组织维护

**为开发者提供的声明式黑板多智能体编排框架**

Flock 是一个基于黑板（blackboard）模式的多智能体编排框架：每个 agent 以 Pydantic 模型声明消费与发布的类型化 artifact，工作流由订阅关系自然产生，无需手工连边。内置决策模型路由（Choice/YesNo/Scale/Checklist）、语义订阅（本地 ONNX 嵌入）、调度、可见性控制、SQLite/Dapr 持久化、实时仪表盘与 OpenTelemetry 追踪，支持 Microsoft Foundry 托管与 MCP 工具接入，以 Python 包形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pydantic 模型作为契约，agent 按类型订阅自动形成工作流
- 决策模型在单次前向中给出带校准概率的类型化判定
- 语义订阅用本地 all-MiniLM-L6-v2 嵌入，无需外部 API
- 内置仪表盘、REST API、OpenTelemetry 追踪与持久化存储

## 适用场景

- 将多角色协作的 LLM 流水线按订阅声明式组合
- 对工单/文档做分类路由与合规检查清单判定
- 需要多进程共享黑板或定时触发的 agent 系统搭建
- 通过仪表盘可视化调试与追踪 agent 运行

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: Flock orchestrates AI agents on a **blackboard**. Each agent declares which typed artifacts it consumes and which i
> L211: - **Engines** decide how an agent turns inputs into outputs: DSPy (the default), decision models or your own logic

## 星数曲线

```mermaid
xychart-beta
    title "whiteducksoftware/flock 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-22"]
    y-axis "stars" 126 --> 131
    line [127, 128, 129, 130, 130]
```

2026-11-23 127 → 2026-12-22 130（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e95b04e16293` · [字段定义](../../DATASET.md)*
