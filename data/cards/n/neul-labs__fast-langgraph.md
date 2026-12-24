# neul-labs/fast-langgraph

⭐ 29 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/neul-labs/fast-langgraph) · [官网](https://fast-langgraph.neullabs.com) · 组织维护

**为 LangGraph 提供加速组件的 Rust 加速库**

面向使用 LangGraph 构建 AI agent 的开发者，将检查点持久化、状态合并、执行器复用与 LLM 响应缓存等热点路径移入 Rust 实现，保持与 LangGraph 的 API 兼容。提供两种加速方式：通过环境变量或 patch 调用实现无需改代码的透明加速；或直接使用 RustSQLiteCheckpointer、@cached、langgraph_state_update 等组件。附带 GraphProfiler 性能分析工具。性能数据部分正在重新测量（#13），@cached 在模拟 LLM 调用、90% 命中率下标注约 10x 提速。要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 实现的 SQLite 检查点器，可替换 LangGraph 默认 SQLite checkpointer
- 环境变量 FAST_LANGGRAPH_AUTO_PATCH=1 即可透明加速现有 LangGraph 应用
- @cached 装饰器缓存 LLM 响应以减少重复 API 调用
- GraphProfiler 以低开销定位图执行瓶颈

## 适用场景

- LangGraph agent 生产环境中降低检查点与高频状态更新开销
- 对重复 prompt 缓存 LLM 响应以节省 API 成本
- 为现有 LangGraph 应用在不改代码的情况下开启加速
- 分析 agent 图执行的性能瓶颈

## 场景标签

 · 领域:LLM 基础设施/agent 框架加速

## 证据(README 行号)

> L7: **Rust accelerators for LangGraph — Rust-backed checkpointing, state updates and caching.** Drop-in components that 
> L20: Fast-LangGraph solves these by reimplementing critical paths in Rust while maintaining full API compatibility.
> L40: Enable transparent acceleration with a single environment variable or function call. No code changes required to yo

## 星数曲线

```mermaid
xychart-beta
    title "neul-labs/fast-langgraph 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-24"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29, 29]
```

2026-11-25 28 → 2026-12-24 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `41fa880e0c92` · [字段定义](../../DATASET.md)*
