# sudhanshu-shivam-dev/agent-harness-from-scratch

⭐ 10 · Python · MIT · 推送 2026-06-23 · [GitHub](https://github.com/sudhanshu-shivam-dev/agent-harness-from-scratch) · 个人维护

**纯 Python 从零实现的 ReAct Agent 框架，含评测与护栏**

用纯 Python 从零实现的最小化 ReAct Agent 框架，不依赖 LangChain/LlamaIndex。核心包括：think-act-observe 循环、ExecutionContext 状态与 token/步数预算、自动生成 JSON schema 的 @tool 装饰器、分层记忆（滑动窗口+摘要、向量召回）、工具输出注入防护、查询感知的确定性上下文压缩器，以及规则/轨迹/LLM-as-judge 三层评测。默认用 MockLLM 零配置运行，设置 OPENAI_API_KEY 后切换真实模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @tool 装饰器从函数签名自动生成 JSON schema
- 三层评测：规则、轨迹级评分、可选 LLM-as-judge
- ToolOutputGuard 屏蔽间接提示注入
- 确定性 MockLLM 支持无 API key 运行

## 适用场景

- 学习 Agent 运行时内部机制：循环、记忆、预算控制
- 为 Agent 任务集构建轨迹级评测与回归检查
- 给工具调用链路加提示注入防护
- 演示上下文压缩以控制 token 消耗

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A minimal, production-shaped **ReAct agent framework** built from first principles in pure Python — no LangChain, no
> L48: - **Evaluation harness** — runs the agent over a task set, logs full trajectories, and scores with rule-based, **tr

## 星数曲线

```mermaid
xychart-beta
    title "sudhanshu-shivam-dev/agent-harness-from-scratch 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-16 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `d34981322e04` · [字段定义](../../DATASET.md)*
