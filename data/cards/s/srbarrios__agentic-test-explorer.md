# srbarrios/agentic-test-explorer

⭐ 42 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/srbarrios/agentic-test-explorer) · [官网](https://oscarbarrios.tech/agentic-test-explorer/) · 个人维护

**AI 驱动的探索性 Web 测试框架，自动找 bug 并生成回放脚本**

基于 LangGraph Swarm 的 Supervisor-Worker 架构，用多个 QA 人格 agent 通过 Playwright 驱动真实浏览器探索任意 Web 应用，寻找 bug、渲染异常与未脚本化的边界情况。发现 bug 时将动作记录（Action Tape）翻译为可复现的 Playwright spec 脚本并生成 Markdown 测试报告。带四级跨会话记忆（Langmem）、断点续跑、PR diff 驱动的测试任务生成。通过 config.yaml 适配不同应用；Python 3.11/3.12 环境，源码安装。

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

- Record-and-Translate 引擎：agent 发 JSON 意图，确定性引擎执行并记录，bug 自动生成 reproduction_*.spec.ts
- 四级跨会话记忆（语义/情景/程序化/优先级），agent 提示词与路由规则可自我优化
- Bring-Your-Own MCP 与 Agent Skills，框架不内置任何 MCP 服务器
- GitHub PR URL 自动生成针对性测试任务，可选立即执行

## 适用场景

- 让 agent 自动探索 Web 应用找未脚本化的 bug
- 根据 GitHub PR 的代码改动生成针对性回归测试
- 从 bug 目录自动生成回归测试任务（--regression）
- 导出应用模型（页面、选择器可靠性、quirks）作为测试资产

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A product-agnostic, AI-driven exploratory test framework that intelligently
> L8: Powered by a **LangGraph Swarm** architecture, **Playwright**, and your choice of
> L116: - `src/agentic_explorer/utils/llm.py` — `make_llm()` multi-provider factory; supports

## 星数曲线

```mermaid
xychart-beta
    title "srbarrios/agentic-test-explorer 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 35 --> 43
    line [36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-25 36 → 2026-12-24 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `57e1b7828282` · [字段定义](../../DATASET.md)*
