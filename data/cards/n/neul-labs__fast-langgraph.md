# neul-labs/fast-langgraph

⭐ 29 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/neul-labs/fast-langgraph) · [官网](https://fast-langgraph.neullabs.com) · 组织维护

**为 LangGraph 提供 Rust 加速组件的库**

以 drop-in 组件形式加速 LangGraph 的热点路径：Rust 实现的 SQLite checkpoint 存储、状态合并函数 langgraph_state_update、跨调用复用 ThreadPoolExecutor，以及 @cached 装饰器缓存 LLM 响应以减少重复调用。提供自动 shim 补丁（环境变量或 patch_langgraph()，无需改代码）和手动显式调用两种模式，并附 GraphProfiler 性能分析器。需要 Python 3.10+，兼容 LangGraph 1.0.5/1.1.10，MIT 许可。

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

- RustSQLiteCheckpointer 替换 LangGraph 默认 SQLite checkpointer
- 环境变量 FAST_LANGGRAPH_AUTO_PATCH=1 启用透明加速，无需改代码
- @cached LLM 响应缓存（README 标注 ~10x，模拟调用、90% 命中率）
- GraphProfiler 图执行性能分析

## 适用场景

- 加速 LangGraph 有状态 agent 的 checkpoint 持久化
- 缓存重复 prompt 的 LLM 响应以减少 API 调用
- 高频状态更新的图执行性能剖析

## 场景标签

 · 领域:LLM 基础设施/agent 框架加速

## 证据(README 行号)

> L7: **Rust accelerators for LangGraph — Rust-backed checkpointing, state updates and caching.** Drop-in components that 
> L20: Fast-LangGraph solves these by reimplementing critical paths in Rust while maintaining full API compatibility.
> L164: - Tested with LangGraph 1.0.5 and 1.1.10; newer releases are not yet covered by CI (#15)

## 星数曲线

```mermaid
xychart-beta
    title "neul-labs/fast-langgraph 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-19"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29, 29]
```

2026-11-20 28 → 2026-12-19 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `df3240ee3991` · [字段定义](../../DATASET.md)*
