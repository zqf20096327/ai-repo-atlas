# nshkrdotcom/DSPex

⭐ 20 · Elixir · MIT · 推送 2026-11-11 · [GitHub](https://github.com/nshkrdotcom/DSPex) · 组织维护

**让 Elixir 开发者调用 DSPy 框架编写声明式 LLM 程序**

DSPex 通过 SnakeBridge 生成的 `Dspy.*` 绑定把 Stanford NLP 的 DSPy 框架接入 Elixir，当前版本固定对应 DSPy 3.5.0；另提供基于 Universal FFI 的薄封装 `DSPex`。开发者可在 Elixir 中使用 Signatures、Predict、ChainOfThought、优化器等 DSPy 能力，经由 gRPC 桥接由 Snakepit 管理 Python 进程。依赖 Python 3.10+ 与 uv，通过 Hex（mix.exs）安装；RLM 示例另需可选的 Deno 运行时。面向 Elixir/BEAM 生态的开发者。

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

- 生成式 `Dspy.*` 绑定镜像 DSPy 包结构 + 薄 FFI 封装两层 API
- 支持 Signatures、Predict、ChainOfThought、优化器等 DSPy 能力
- 内置面向 ML 推理工作负载的超时配置（默认 10 分钟档）
- 提供 20 个示例，含 QA、RAG、代码生成、GEPA/RLM 多池流水线

## 适用场景

- 在 Elixir 项目中编排 DSPy 的预测与思维链模块
- 用 BootstrapFewShot/GEPA 做 LLM 程序的提示优化
- 构建 RAG、多跳问答、实体抽取等 LLM 应用原型

## 场景标签

`提示工程` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L13: DSPex brings DSPy — Stanford NLP's framework for programming language models — to Elixir. It ships with SnakeBridge
> L37: Add DSPex to your `mix.exs`:
> L42:     {:dspex, "~> 0.14.0"}

## 星数曲线

```mermaid
xychart-beta
    title "nshkrdotcom/DSPex 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-25 21 → 2026-12-24 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1f5d6bb14057` · [字段定义](../../DATASET.md)*
