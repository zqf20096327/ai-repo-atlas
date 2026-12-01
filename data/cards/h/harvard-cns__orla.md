# harvard-cns/orla

⭐ 264 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/harvard-cns/orla) · [官网](https://orlaserver.github.io/) · 组织维护

**面向 Agent 工作流的运行时执行层，供开发者监控与调优**

Orla 是一个 Go 编写的运行时自适应执行层，位于 agent 与推理后端之间：通过运行 ID 标注与阶段标签（如 search/answer）组织调用，按阶段比较延迟与成本，开启 capture 后可查看请求与响应体；optimizer 读取指标并更新执行策略，支持回放固定负载研究执行策略。附带 Kittens 组件，在自有基础设施上提供 Linux 沙箱 worker，支持磁盘状态检查点、恢复与重启，自称是 Fly.io Sprites 的开源替代。由哈佛 SEAS 实验室维护，并提供 demo 论文的 BibTeX。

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

- 按运行 ID 与阶段标签聚合调用，比较各阶段延迟与成本
- optimizer 读取指标并更新执行策略，支持 A/B 换模型对比
- Kittens：Linux 沙箱 worker，支持检查点/恢复/重启
- 固定负载回放，用于受控条件下研究执行策略

## 适用场景

- 监控生产环境的 agent 运行，按阶段分析延迟与成本
- 上线前用同一批问题对比不同模型的成本与质量
- 在自有基础设施上为 agent 提供可检查点恢复的沙箱 worker
- 回放固定负载研究队列优先级等执行策略对延迟的影响

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Orla is a runtime-adaptive execution layer for agents. You can use Orla to
> L23: An agent harness sends requests through Orla to inference backends. An optimizer reads metrics and updates executio
> L49: Kittens are fungible workers for agents. Each kitten provides a Linux sandbox on your infrastructure. You can check

## 星数曲线

```mermaid
xychart-beta
    title "harvard-cns/orla 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-25", "2026-12-01"]
    y-axis "stars" 260 --> 265
    line [261, 263, 264, 264]
```

2026-10-29 261 → 2026-12-01 264（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `de073d5b3b5d` · [字段定义](../../DATASET.md)*
