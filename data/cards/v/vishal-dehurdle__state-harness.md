# vishal-dehurdle/state-harness

⭐ 18 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/vishal-dehurdle/state-harness) · [官网](https://vishalvermalabs.com/papers/empirical-lyapunov-stability-agent-failure) · 个人维护

**给 LLM agent 的运行时监控库：早期终止失控任务并给出原因**

以 Rust 核心（PyO3 封装）+ Python SDK 形式提供的 agent 运行时监控工具：基于 Lyapunov 能量函数跟踪 token 消耗相对 warmup 基线的增长比，连续超阈值即触发干预，并从能量轨迹分类失败模式（上下文螺旋、重试风暴、策略漂移等）与给出修复建议，全程不产生额外 LLM 调用。提供 GrowthRatioGuard/BoundaryGuard、装饰器用法、LangGraph 与 CrewAI 适配器、CLI 模拟命令及结构化输出。README 自述不提升解决率，适用于搜索树型长循环 agent 与平台级失败诊断，不适合少于 10 轮的 ReAct 循环。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lyapunov 能量监控触发并分类失败模式，无需额外 LLM 调用
- 提供 LangGraph、CrewAI 适配器与原生 Python 钩子三种接入方式
- 核心机制以 Rust 实现并附带 CLI simulate 命令
- README 附带 3,175 次运行的消融与多试验基准数据

## 适用场景

- 为搜索树型 agent 的分支成本做预算熔断与诊断
- 平台团队在运行时导出 OpenTelemetry 失败分类
- 基准测试中识别单次运行差异是否属于噪声

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: Lyapunov-stability monitor for multi-turn LLM agents. Detects token spirals, classifies failure patterns, and tells
> L30: State-harness monitors token consumption relative to a warmup baseline via a Lyapunov energy function. When the gro
> L56: - **Platform teams at scale** — failure classification at the edge, exported as OpenTelemetry attributes.

## 星数曲线

```mermaid
xychart-beta
    title "vishal-dehurdle/state-harness 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cc8f5d8a184f` · [字段定义](../../DATASET.md)*
