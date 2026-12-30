# fox1245/NeoGraph

⭐ 13 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fox1245/NeoGraph) · [官网](https://fox1245.github.io/NeoGraph/) · 个人维护

**C++20 有状态图工作流引擎与持久化 Agent 运行时库**

自称 "LangGraph for C++"：将确定性 superstep 图执行（Pregel 风格通道/规约器、Send 扇出、中断恢复、逐步检查点与时间回放）与基于沙箱 QuickJS 的持久化程序运行时分离，后者的状态通过 SQLite/PostgreSQL/内存/WASM 存储与 CAS 日志、租约机制持久化。提供 SchemaProvider 类型化 LLM 供应商契约、MCP 客户端/服务端、A2A/ACP/gRPC 协议适配，附 Python（pybind11 预编译轮子）与 Emscripten WASM 绑定。面向需要在 C++ 侧构建有状态、可恢复 Agent 工作流的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++20 Pregel 风格图执行：类型化通道/规约器、Send/Command、中断与 human-in-the-loop 恢复
- 持久化检查点（PerStep/AtBarriers）、时间回放，存储后端含 SQLite、PostgreSQL 16+、WASM（PGlite/NODEFS）
- 沙箱 QuickJS ES2023 ProgramRuntime：CAS 日志转换、租约与 reconnect/fork
- 协议支持：MCP 客户端/服务端、A2A、ACP、依赖-free gRPC 客户端

## 适用场景

- 在 C++ 项目中构建带检查点与恢复能力的 LLM Agent 工作流
- 将既有 LangGraph 图迁移到 C++ 运行时
- 为 Agent 提供多租户、可持久化的程序编排层
- 在浏览器/WASM 环境运行图引擎（Emscripten 构建）

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: NeoGraph `0.18.1` is a C++20 stateful graph workflow engine and durable agent program runtime ("LangGraph for C++")
> L18: - **Stateful Graph Execution (`neograph::graph`)**: Pregel-style parallel supersteps over typed channels and reduce
> L21: - **Typed Providers & Agent Protocols**: `SchemaProvider` SDK `0.4.8` (interface revision 7 / shared ABI 7, `spna3`

## 星数曲线

```mermaid
xychart-beta
    title "fox1245/NeoGraph 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e221e769dbd4` · [字段定义](../../DATASET.md)*
