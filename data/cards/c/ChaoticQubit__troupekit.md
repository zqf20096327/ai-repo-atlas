# ChaoticQubit/troupekit

⭐ 8 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ChaoticQubit/troupekit) · [官网](https://troupekit.org) · 个人维护

**Rust 编写的 LLM agent 框架：工具、记忆、RAG 与可恢复工作流**

用 Rust 编写 LLM agent 的框架：以 `#[agent]` 宏或 persona TOML 定义 agent，提供工具注册、记忆、关键词/向量/混合检索与可断点恢复的图工作流，检查点存入单个 SQLite 文件，进程被杀后可续跑。模型可接入 Anthropic/OpenAI/Gemini 或任意 OpenAI 兼容服务，也可通过 llama.cpp 在本机跑 GGUF 模型，并可按路由策略逐次调用选择。含 CLI、UniFFI 与 PyO3 绑定。项目处于 0.4 版本，API 可能在小版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- SQLite 检查点的 durable 工作流，进程被 SIGKILL 后可恢复
- 支持关键词、向量与混合检索（HNSW 与量化索引）
- 云端与本地 GGUF 模型统一调用，路由策略可逐次选择
- 提供 Rust、Swift/Kotlin（UniFFI）、Python（PyO3）多语言入口

## 适用场景

- 在 Rust 程序内构建带工具调用的 agent
- 构建需要崩溃恢复的长时间运行工作流
- 对本机文档建立可搜索的知识检索
- 在无 Python 运行时的环境中运行 agent

## 场景标签

`Agent 框架` `RAG` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: # Troupekit: a Rust framework for LLM agents
> L14: Troupekit is an open-source Rust framework for LLM agents that run inside your own program. You write an agent as a
> L24: The model can be hosted or local. Troupekit calls Anthropic, OpenAI, Gemini and any OpenAI-compatible server, or ru

## 星数曲线

```mermaid
xychart-beta
    title "ChaoticQubit/troupekit 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 8, 8]
```

2026-12-04 4 → 2026-12-24 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `2668e6808f03` · [字段定义](../../DATASET.md)*
