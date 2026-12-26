# neul-labs/fast-langgraph

⭐ 30 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/neul-labs/fast-langgraph) · [官网](https://fast-langgraph.neullabs.com) · 组织维护

**为 LangGraph 提供 Rust 加速组件的 Python 库**

用 Rust 重新实现 LangGraph 的热点路径，提供三类加速：Rust 后端的 SQLite checkpoint 持久化、高频 state 合并更新，以及 LLM 响应缓存装饰器与 executor 复用。支持两种接入方式：通过环境变量或 patch_langgraph() 自动透明加速（无需改代码），或直接导入组件手动替换（需少量改动）。另提供 GraphProfiler 性能分析工具与示例目录。以 pip/uv 安装的 Python 包分发，MIT 许可，要求 Python 3.10+，CI 针对锁定的 LangGraph 1.1.10 与最新 1.3.x 跑测试。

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

- RustSQLiteCheckpointer 作为 LangGraph SQLite checkpointer 的 drop-in 替换
- @cached 装饰器缓存 LLM 响应（README 给出模拟调用 90% 命中率下 ~10x 数据）
- 环境变量 FAST_LANGGRAPH_AUTO_PATCH=1 启用自动透明加速，无需改代码
- GraphProfiler 以最小开销定位图执行瓶颈

## 适用场景

- 现有 LangGraph 应用不改代码启用透明加速
- agent 状态持久化需要 Rust 后端的 SQLite checkpoint
- 重复 prompt 场景缓存 LLM 响应以减少 API 调用
- 高频状态更新场景做性能剖析与优化

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Rust accelerators for LangGraph — Rust-backed checkpointing, state updates and caching.** Drop-in components that 
> L20: Fast-LangGraph solves these by reimplementing critical paths in Rust while maintaining full API compatibility.
> L163: - Python 3.10+

## 星数曲线

```mermaid
xychart-beta
    title "neul-labs/fast-langgraph 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29, 30]
```

2026-11-27 28 → 2026-12-26 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b2adede1d00f` · [字段定义](../../DATASET.md)*
