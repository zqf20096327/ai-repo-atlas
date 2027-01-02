# thaw-ai/thaw

⭐ 10 · Python · Apache-2.0 · 推送 2026-07-02 · [GitHub](https://github.com/thaw-ai/thaw) · [官网](https://thaw.sh) · 组织维护

**为 RL/agent 团队将 vLLM/SGLang 会话快照、分支、差异化为文件**

Rust 核心 + PyO3 绑定的工具，把运行中的 vLLM/SGLang 会话（权重 + KV cache + 前缀哈希表 + 调度器状态）固化为 .thaw/.thawkv 持久文件，提供 checkpoint/branch/diff/checkout/log 等 git 风格动词。inspect/diff/log/rewind 路径无需 GPU，可在笔记本运行；checkout 恢复跳过 prefill。面向 RL 后训练团队、编码 agent 并行探索与平台/框架团队，提供 CLI、Python API、OpenAI 兼容 server 与 LangGraph 集成。vLLM 与 SGLang 不能共存于同一环境。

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

- 会话快照含权重、KV cache、前缀哈希表与调度器状态，可存至 S3
- inspect/diff/log/rewind 无需 GPU，checkout 跳过 prefill
- ForkPool 预热池 fork 达 0.88s/轮（H100, Llama-3.1-8B）
- thaw serve 提供多模型预热槽位的 OpenAI 兼容 server

## 适用场景

- RL 训练循环从共享 trunk fork 多个 rollout，免去每次分支的 prefill 开销
- 编码 agent 并行探索多个解法分支并对比分歧点
- 跨进程/pod 迁移推理会话或多模型热切换

## 场景标签

`推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L12: **git for live LLM agent sessions.**
> L63: - **Platform + framework teams.** `thaw.fork(llm)` returns a portable, serializable handle you can ship across proc

## 星数曲线

```mermaid
xychart-beta
    title "thaw-ai/thaw 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d6d2b9819af9` · [字段定义](../../DATASET.md)*
