# srbarrios/agentic-test-explorer

⭐ 38 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/srbarrios/agentic-test-explorer) · [官网](https://oscarbarrios.tech/agentic-test-explorer/) · 个人维护

**AI 驱动的探索式 Web 测试框架：自动找 bug 并生成可复现脚本**

面向 Web 应用的探索式测试框架，通过 config.yaml 配置目标应用，由 LangGraph Swarm 架构的多个 QA persona agent 驱动真实浏览器（Playwright）探索页面、发现 bug 与渲染异常。每个 bug 自动生成可复现的 Playwright spec 脚本与 Markdown 测试报告；支持四层跨会话记忆（Langmem）、MCP 服务器与 Agent Skills 外挂、GitHub PR diff 驱动的定向测试生成、断点续跑与回归任务自动生成。使用前需 Python 3.11/3.12 并配置 LLM API key。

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

- LangGraph Swarm 多 persona agent 驱动 Playwright 浏览器探索
- 每个 bug 自动生成可复现 reproduction_*.spec.ts 脚本与截图证据
- 四层跨会话记忆（语义/情景/程序化/优先级），prompt 自我优化
- 传入 GitHub PR URL 自动生成针对变更影响的测试任务

## 适用场景

- 对任意 Web 应用做无人值守探索式测试找 bug
- 根据 GitHub PR 代码变更自动生成定向 UI 测试
- 从历史 bug 目录自动生成回归测试任务
- 导出应用模型（页面、选择器可靠性、已知缺陷）

## 场景标签

`浏览器自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A product-agnostic, AI-driven exploratory test framework that intelligently
> L8: Powered by a **LangGraph Swarm** architecture, **Playwright**, and your choice of
> L144: * **Persona-Driven QA Agents**: Three standard QA personas plus five advanced agents —

## 星数曲线

```mermaid
xychart-beta
    title "srbarrios/agentic-test-explorer 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-26", "2026-12-02", "2026-12-07"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38, 38]
```

2026-11-07 34 → 2026-12-07 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `9e058488c2af` · [字段定义](../../DATASET.md)*
