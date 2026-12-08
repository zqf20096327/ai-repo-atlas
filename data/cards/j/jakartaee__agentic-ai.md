# jakartaee/agentic-ai

⭐ 44 · Java · EPL-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/jakartaee/agentic-ai) · [官网](https://jakartaee.github.io/agentic-ai/) · 组织维护

**Jakarta EE 上的 AI agent 标准 API 规范**

Jakarta EE 生态下的厂商中立 API 规范项目，定义在 Jakarta EE 运行时上构建、部署和运行 AI agent 的通用模式与生命周期。1.0 版提供 @Agent/@Trigger/@Decision/@Action/@Outcome 注解编程模型和轻量 LLM facade，底层可插拔接入 LangChain4j、Spring AI 等现有 LLM API，支持 unwrap 直达底层能力。含 API 模块、规范文档、TCK 兼容性测试与示例应用，Maven 构建，目标平台为 Java SE 17+ 与 Jakarta EE 10+，1.0 工作流为同步执行。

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

- 注解驱动 agent 定义：@Agent/@Trigger/@Decision/@Action/@Outcome
- 可插拔 LLM facade，底层可接 LangChain4j 与 Spring AI，支持 unwrap()
- 配套 TCK 兼容性测试与规范文档（AsciiDoc）
- 示例可运行本地 Ollama 模型，无需 API key

## 适用场景

- 在 Jakarta EE 应用中以标准化注解方式编写 AI agent
- 编写需在运行时动态调整工作流的 agent
- 让多个 agent 通过 CDI 事件协作触发

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Jakarta Agentic AI project provides a set of vendor-neutral APIs that make
> L32: * Provides a very minimal facade to access more foundational AI capabilities,
> L161: This is not an LLM API. It is an API that will help you write better AI agents

## 星数曲线

```mermaid
xychart-beta
    title "jakartaee/agentic-ai 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 44, 44]
```

2026-11-08 40 → 2026-12-08 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7c05e7e67b3d` · [字段定义](../../DATASET.md)*
