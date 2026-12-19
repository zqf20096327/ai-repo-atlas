# jakartaee/agentic-ai

⭐ 44 · Java · EPL-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jakartaee/agentic-ai) · [官网](https://jakartaee.github.io/agentic-ai/) · 组织维护

**Jakarta EE 上的 AI agent 构建规范 API**

Jakarta EE 生态下的供应商中立规范项目，提供一组注解（@Agent/@Trigger/@Decision/@Action/@Outcome）与轻量 LLM 门面，用于在 Jakarta EE 运行时上定义、部署和运行 AI agent。1.0 通过 CDI 事件触发 agent 工作流，支持与 Validation/REST/Persistence 等 Jakarta API 集成；LLM 访问经门面委托给 LangChain4j、Spring AI 等实现，可 unwrap 直接使用。定位为规范而非 LLM API，配套 TCK 兼容性测试，Maven 构建，目标平台 Java SE 17+ / Jakarta EE 10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | EPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- @Agent/@Trigger/@Decision/@Action/@Outcome 注解定义 agent 与工作流
- 轻量 LLM 门面，可插拔接入 LangChain4j 与 Spring AI
- 基于 CDI 事件的多 agent 协作与动态工作流
- 含 TCK 兼容性测试与示例应用

## 适用场景

- 在 Jakarta EE 企业应用中以标准方式构建 AI agent
- 为 Jakarta EE 编写可切换 LLM 实现的 agent 代码
- 实现运行时动态调整工作流的 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Jakarta Agentic AI project provides a set of vendor-neutral APIs that make
> L4: it easy, consistent, and reliable to build, deploy, and run AI agents on Jakarta
> L161: This is not an LLM API. It is an API that will help you write better AI agents

## 星数曲线

```mermaid
xychart-beta
    title "jakartaee/agentic-ai 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-03", "2026-12-19"]
    y-axis "stars" 40 --> 45
    line [41, 42, 44, 44]
```

2026-11-20 41 → 2026-12-19 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d27431fb835c` · [字段定义](../../DATASET.md)*
