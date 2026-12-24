# emanueleielo/advisor-middleware

⭐ 44 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/emanueleielo/advisor-middleware) · [官网](https://pypi.org/project/advisor-middleware/) · 个人维护

**给 DeepAgents 代理接入 Anthropic Advisor 策略的中间件**

将 Anthropic 的 Advisor Strategy 实现为 DeepAgents 的可插入中间件：小型执行模型全程运行，仅在关键决策点咨询大型顾问模型。提供两种模式——Anthropic 执行器时注入服务端 `advisor_20260301` 工具的原生模式，以及任何 provider 可用的直接 LLM 调用回退模式。内置 provider 自动检测、max_uses 费用护栏、上下文筛选配置与跨线程使用量内省 API。面向使用 LangChain/DeepAgents 构建代理的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种运行模式：Anthropic 原生 API 工具与任意 provider 的回退模式
- max_uses_per_turn / max_uses_per_session 顾问调用费用护栏
- ContextCurationConfig 控制转发给顾问的上下文（消息数、字符预算等）
- 跨线程使用量内省 API，LRU 线程状态跟踪

## 适用场景

- 让廉价执行模型代理在卡住的难点上咨询强模型
- 为 DeepAgents 代理控制顾问模型的调用预算
- 跨多个模型 provider 搭配执行器与顾问组合

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: **advisor-middleware** makes this a single import for DeepAgents. It handles provider detection, native API routing
> L42: The middleware operates in **two modes** depending on the executor's provider:
> L44: - **Native mode** (Anthropic executor): Injects the `advisor_20260301` server-side tool spec. The API handles every

## 星数曲线

```mermaid
xychart-beta
    title "emanueleielo/advisor-middleware 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-25 44 → 2026-12-24 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cc77c830b98c` · [字段定义](../../DATASET.md)*
