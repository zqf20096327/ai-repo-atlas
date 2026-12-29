# madeinplutofabio/neural-computation-protocol

⭐ 15 · Rust · Apache-2.0 · 推送 2026-11-06 · [GitHub](https://github.com/madeinplutofabio/neural-computation-protocol) · [官网](https://crates.io/crates/ncp-runtime) · 个人维护

**为 agent 开发者提供可复用沙箱化 WASM 工作流，替代不必要的 LLM 调用**

NCP 是面向 AI agent 的工作流执行协议与运行时：将确定性业务逻辑封装为 WebAssembly Brick 组成的图，打包成带 SHA-256 校验的版本化工作流包，供多个 agent 通过 Python SDK、MCP 或 LangGraph 安装与调用，从而让语言模型只处理需要智能的任务。参考运行时基于 Wasmtime，默认不向 Brick 暴露文件系统、网络或 WASI，并有内存与输出限制；工作流可多版本并存，本地运行无需中央注册表或托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WASM Brick 组成可复用、可审计、可重放的执行图
- 工作流打包为版本化 archive，跨 agent 与框架安装复用
- Wasmtime 沙箱执行：默认无文件系统/网络/WASI 暴露，含内存与输出限制
- 提供 Python SDK、MCP server 与 LangGraph 三种集成

## 适用场景

- 将多个 AI agent 共用的确定性规则逻辑实现一次并分发复用
- 减少 agent 中可用普通软件处理的 LLM 调用以降低 token 开销
- 在自有基础设施上本地运行沙箱化的可追溯工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: NCP lets developers move that work into **reusable, sandboxed WebAssembly workflows**, keeping AI models for the ta
> L81: NCP doesn't replace language models, agent frameworks, or general-purpose programming. It gives them a reusable exe
> L127: - **Framework integration:** Reuse installed workflows through Python, MCP, and LangGraph.

## 星数曲线

```mermaid
xychart-beta
    title "madeinplutofabio/neural-computation-protocol 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-20", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [15, 14, 15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e72b81a5acd2` · [字段定义](../../DATASET.md)*
