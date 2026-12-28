# neul-labs/fast-langgraph

⭐ 31 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/neul-labs/fast-langgraph) · [官网](https://fast-langgraph.neullabs.com) · 组织维护

**给 LangGraph 用户的 Rust 加速组件库**

为 LangGraph 提供的 Rust 加速组件集：将检查点持久化、状态合并、执行器复用与 LLM 响应缓存四类热路径移入 Rust 实现，保持 API 兼容。支持通过环境变量或 patch 函数对现有 LangGraph 应用透明加速，也提供 RustSQLiteCheckpointer、@cached 装饰器、langgraph_state_update 等显式组件，并附带性能分析器 GraphProfiler。安装走 pip/uv，MIT 许可，由 Neul Labs 维护。性能数据部分标注正在重新测量（#13）。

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

- 通过环境变量或 patch_langgraph() 对现有应用透明加速，无需改代码
- RustSQLiteCheckpointer 作为 LangGraph SQLite checkpointer 的 drop-in 替换
- @cached 装饰器缓存 LLM 响应（README 标注约 10x，模拟调用、90% 命中率）
- GraphProfiler 对图执行进行性能分析

## 适用场景

- 生产环境 LangGraph 应用检查点持久化成为瓶颈时替换 checkpointer
- 重复提示词场景下缓存 LLM 响应以减少 API 调用
- 高频状态更新的 agent 图执行性能优化
- 定位 LangGraph 图执行中的性能瓶颈

## 场景标签

 · 领域:LLM 基础设施/agent 框架加速

## 证据(README 行号)

> L7: **Rust accelerators for LangGraph — Rust-backed checkpointing, state updates and caching.** Drop-in components that 
> L20: Fast-LangGraph solves these by reimplementing critical paths in Rust while maintaining full API compatibility.
> L172: - Python 3.10+

## 星数曲线

```mermaid
xychart-beta
    title "neul-labs/fast-langgraph 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 29, 30, 31, 31]
```

2026-11-29 28 → 2026-12-28 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9fceac59e451` · [字段定义](../../DATASET.md)*
