# harvard-cns/orla

⭐ 264 · Go · MIT · 推送 2026-12-03 · [GitHub](https://github.com/harvard-cns/orla) · [官网](https://orlaserver.github.io/) · 组织维护

**面向 agent 工作流的运行时自适应执行与监控层**

Orla 是哈佛大学 SEAS 实验室开源的 agent 执行层：agent harness 经由 Orla 向推理后端发送请求，优化器读取指标并更新执行策略。支持按阶段标注调用、以统一 run ID 聚合观测，比较各阶段的延迟与成本，开启 capture 后可查看请求与响应体；支持重放固定负载以在受控条件下研究执行策略。附带 Kittens 组件，提供可检查点/恢复的 Linux 沙箱 worker 池，自称是 Fly.io Sprites 的开源替代。以 Go 编写，通过 go install 安装 daemon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按阶段标注与 run ID 聚合，比较延迟与成本
- 重放固定负载研究执行策略（如队列优先级对延迟的影响）
- Kittens：可检查点/恢复的 Linux 沙箱 worker 池
- 自称 Sprites 的开源替代并提供迁移指南

## 适用场景

- 监控生产环境 agent 运行的各阶段延迟与成本
- 在切换某阶段模型前对比成本与回答质量
- 为 agent 执行策略研究搭建可重放的实验环境
- 在自有基础设施上为 agent 提供可恢复的沙箱 worker

## 场景标签

`LLM 可观测性` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: Orla is a runtime-adaptive execution layer for agents. You can use Orla to
> L23: An agent harness sends requests through Orla to inference backends. An optimizer reads metrics and updates executio
> L31:  Orla is a project of Dr. Minlan Yu's lab at Harvard SEAS.

## 星数曲线

```mermaid
xychart-beta
    title "harvard-cns/orla 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-12-06"]
    y-axis "stars" 260 --> 265
    line [261, 263, 264, 264]
```

2026-11-06 261 → 2026-12-06 264（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9067dd60fff8` · [字段定义](../../DATASET.md)*
