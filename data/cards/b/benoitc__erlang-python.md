# benoitc/erlang-python

⭐ 110 · Erlang · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/benoitc/erlang-python) · 个人维护

**让 Erlang/Elixir 调用 Python 与其 ML 生态的嵌入式互操作库**

erlang_python 将 Python 嵌入 BEAM 虚拟机，通过 dirty NIF 在 dirty scheduler 上执行 Python，不阻塞 Erlang 调度器；提供函数调用、表达式求值、生成器流式迭代、async/await、双向回调与消息传递，并支持三种并行模式（worker、OWN_GIL 子解释器、BEAM 进程扇出）。面向 Erlang/Elixir 开发者，README 给出嵌入向量、语义搜索、RAG 与 LLM 示例。要求 OTP 28+、Python 3.12+ 与 C 编译器，用 rebar3 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dirty NIF 执行，Python 不阻塞 BEAM 调度器
- 三种并行模式：worker 线程、OWN_GIL 子解释器（Python 3.14+）、BEAM 进程
- 支持 venv 激活、Python→Erlang 日志转发与分布式追踪
- 进程级隔离的 Python 环境与 ETS 共享状态 API

## 适用场景

- 在 Erlang/Elixir 应用中调用 Python 的 ML/嵌入模型
- 构建 Erlang 与 Python 混合的 RAG 或语义搜索服务
- 用 OTP 监督模式管理带状态的 Python actor

## 场景标签

 · 领域:编程语言互操作/ML 基础设施

## 证据(README 行号)

> L7: **Combine Python's ML/AI ecosystem with Erlang's concurrency.**
> L14: erlang_python embeds Python into the BEAM VM, letting you call Python functions,
> L33: - **AI/ML ready** - Examples for embeddings, semantic search, RAG, and LLMs

## 星数曲线

```mermaid
xychart-beta
    title "benoitc/erlang-python 星数(近 2 点)"
    x-axis ["2026-10-26", "2026-11-28"]
    y-axis "stars" 109 --> 111
    line [110, 110]
```

2026-10-26 110 → 2026-11-28 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `ee3a312679bb` · [字段定义](../../DATASET.md)*
