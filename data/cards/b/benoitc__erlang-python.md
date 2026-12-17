# benoitc/erlang-python

⭐ 112 · Erlang · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/benoitc/erlang-python) · 个人维护

**在 Erlang/Elixir 中嵌入运行 Python 代码的 BEAM 互操作库**

将 CPython 嵌入 BEAM VM 的 NIF 库，支持从 Erlang/Elixir 调用 Python 函数、求值表达式、迭代生成器，Python 侧可回调注册的 Erlang 函数并经 erlang.send() 向进程发消息。提供 worker/owngil/isolated 三种执行模式、异步调用、进程绑定环境、venv 隔离、日志与分布式追踪集成。要求 Erlang/OTP 28+、CPython 3.12+ 及 CMake/C 编译器，通过 rebar3 构建，提供 embeddings、语义搜索、RAG 等 AI 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Dirty NIF 执行，Python 调用不阻塞 BEAM 调度器
- worker/owngil/isolated 三种执行模式，支持 free-threaded Python 真并行
- 双向调用与消息传递，Python 代码可调用 Erlang/Elixir 函数
- 提供语义搜索、RAG、AI 聊天等可运行示例

## 适用场景

- 在 Erlang/Elixir 系统中调用 Python 的 ML 库做嵌入与语义搜索
- 在 BEAM 应用中接入 LLM 构建 RAG 流程
- 用 OTP 进程监督模式管理有状态的 Python actor

## 场景标签

 · 领域:编程语言互操作/基础设施

## 证据(README 行号)

> L14: erlang_python embeds Python into the BEAM VM, letting you call Python functions,
> L33: - **AI/ML ready** - Examples for embeddings, semantic search, RAG, and LLMs

## 星数曲线

```mermaid
xychart-beta
    title "benoitc/erlang-python 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-02", "2026-12-12", "2026-12-17"]
    y-axis "stars" 109 --> 113
    line [110, 111, 112, 112]
```

2026-11-18 110 → 2026-12-17 112（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `350c466fbc7a` · [字段定义](../../DATASET.md)*
