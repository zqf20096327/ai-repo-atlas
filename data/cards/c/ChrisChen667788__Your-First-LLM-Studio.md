# ChrisChen667788/Your-First-LLM-Studio

⭐ 79 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · [官网](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · 个人维护 · 中文 README

**面向 Apple Silicon 用户的本地优先 LLM 工作台：对比、微调与评测**

First LLM Studio 是面向 Apple Silicon 的本地优先 LLM 工作台，将本地 MLX 运行时、远程 API 目标、Agent 会话、Compare 对比、Fine-tune、Benchmark 评测、模型发现、运行时恢复与监控面板整合到一个操作面。核心机制是以证据驱动：基准任务固定数据集与评分器、记录运行谱系、可重放评分决策，并公开归档的本地实机运行数据。定位为需要比较模型行为、调试运行时、跑评测和准备 LoRA 适配器的用户，而非聊天外壳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 整合 Agent、Compare、Fine-tune、Benchmark、Models、Retrieval 等 8 个功能路由
- 支持 MLX 本地运行时与 Ollama、llama.cpp 后端适配契约
- MATH-500 全量 500 项评测与评分器重放（归档证据）
- 模型硬件适配提示（hardware-fit）与风险信号

## 适用场景

- 拿新模型与自己日常用的模型在同样提示词下对比
- 在自己 Mac 上验证候选模型是否装得下、跑得动
- 微调 LoRA 适配器并保留数据集、配方到检查点的谱系
- 用固定协议跑基准并为升级决策留存可复查证据

## 场景标签

`LLM 可观测性` `模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L50: First LLM Studio is a local-first LLM workbench for Apple Silicon. It brings local MLX runtimes, remote API targets
> L52: It is not another chat shell. It is built for people who need to compare behavior, debug runtimes, run evals, prepa
> L136: - Runtime Fabric: real MLX, Ollama, and llama.cpp passed 3/3 backends, 6/6 adapter contracts, and 42/42 normalized

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/Your-First-LLM-Studio 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 78 --> 83
    line [81, 82, 81, 79, 79]
```

2026-11-20 81 → 2026-12-19 79（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `94c489593f74` · [字段定义](../../DATASET.md)*
