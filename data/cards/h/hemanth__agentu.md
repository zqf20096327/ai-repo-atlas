# hemanth/agentu

⭐ 20 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hemanth/agentu) · [官网](https://hemanth.github.io/agentu-codelab/) · 个人维护

**给 Python 开发者的 AI agent 运行时：工具隔离与权限开箱即用**

零依赖的 Python agent 运行时：提供多轮 agentic 循环、子进程级工具隔离（只读/写入/危险三级权限）、基于 AST 提取断言生成 JSON Schema 的结构化输出校验与自纠错。支持 Code Mode（LLM 在受限沙箱写 Python 调用工具）、FreeHand 模式、多 agent 流水线（>>/&）、MCP 服务器接入、SQLite 长期记忆与上下文压缩，以及 OpenTelemetry 观测与 CLI。四个协议驱动走 Python 标准库原生 REST/SSE，可部署到 Cloudflare Python Workers。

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

- 子进程工具隔离与只读/写入/危险权限分级
- AST 将类断言编译为 JSON Schema，单次 O(n) 修复畸形 LLM JSON
- Code Mode：LLM 在受限沙箱写类型化 Python 并对运行时错误自纠错
- 四个协议驱动仅用 Python 标准库 asyncio+ssl 通信

## 适用场景

- 在 Python 中构建带权限管控的 tool-use agent
- 将 agent 以 HTTP/SSE/WebSocket 服务或 Cloudflare Worker 部署
- 用 >>/& 组合多 agent 顺序与并行流水线
- 接入 MCP 服务器扩展 agent 工具生态

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Run AI agents in Python with zero dependencies, subprocess tool isolation, AST-compiled contracts, and self-correcti
> L18: `call()` invokes a tool directly. `infer()` runs the async multi-turn agentic loop and returns an `InferResult`.

## 星数曲线

```mermaid
xychart-beta
    title "hemanth/agentu 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-21"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-22 21 → 2026-12-21 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `01a4b88ff62c` · [字段定义](../../DATASET.md)*
