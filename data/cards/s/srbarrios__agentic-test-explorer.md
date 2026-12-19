# srbarrios/agentic-test-explorer

⭐ 42 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/srbarrios/agentic-test-explorer) · [官网](https://oscarbarrios.tech/agentic-test-explorer/) · 个人维护

**AI 驱动的 Web 应用探索式测试框架：自动找 bug 并生成可复现测试**

面向任意 Web 应用的探索式测试框架：通过 config.yaml 配置后，由 LangGraph Swarm 架构的 Supervisor-Worker 多 agent 驱动真实浏览器（Playwright）探索应用、发现 bug 与渲染异常，并将每个 bug 转译为可复现的 Playwright spec 脚本，同时生成 Markdown 测试报告。支持 GitHub PR diff 驱动的定向测试生成、四级跨会话记忆（Langmem）、自愈选择器策略与断点续跑。依赖 Python 3.11/3.12，LLM 支持 Claude（默认）与 Gemini。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Record-and-Translate 引擎：agent 发 JSON 意图，确定性引擎执行并记录 Action Tape，bug 自动生成可复现 spec 脚本
- 8 个 QA persona 分两档（standard/advanced）图路由执行测试任务
- Langmem 驱动的四级跨会话记忆（语义/情景/程序化/优先级）与自改进提示
- 传 PR URL 自动生成覆盖受影响 UI 区域的测试任务

## 适用场景

- 让 AI agent 自主探索我的 Web 应用找未脚本化的边界 bug
- 为每个发现的 bug 自动生成可复现的 Playwright 回归测试
- 根据 GitHub PR 的代码改动自动生成定向 UI 测试任务

## 场景标签

`多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: A product-agnostic, AI-driven exploratory test framework that intelligently
> L8: Powered by a **LangGraph Swarm** architecture, **Playwright**, and your choice of
> L116: - `src/agentic_explorer/utils/llm.py` — `make_llm()` multi-provider factory; supports

## 星数曲线

```mermaid
xychart-beta
    title "srbarrios/agentic-test-explorer 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 43
    line [36, 37, 38, 39, 40, 41, 42]
```

2026-11-20 36 → 2026-12-19 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `682456c5141b` · [字段定义](../../DATASET.md)*
