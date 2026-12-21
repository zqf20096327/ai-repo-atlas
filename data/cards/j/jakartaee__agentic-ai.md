# jakartaee/agentic-ai

⭐ 44 · Java · EPL-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jakartaee/agentic-ai) · [官网](https://jakartaee.github.io/agentic-ai/) · 组织维护

**面向 Jakarta EE 开发者构建与运行 AI 代理的规范 API**

Jakarta EE 生态下的厂商中立 Agentic AI 规范项目，提供 @Agent、@Trigger、@Decision、@Action、@Outcome 等注解定义代理及其生命周期与工作流，附带轻量 LLM facade，底层可插拔接入 LangChain4j 与 Spring AI，并与 Jakarta Validation、REST、Persistence 等 API 集成。定位为规范（含 TCK 兼容性测试），实现可替换；目标平台为 Java SE 17+ 与 Jakarta EE 10+，通过 Maven 构建，官网托管教程。1.0 版刻意保持最小范围，异步编排等能力留待后续版本。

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

- @Agent/@Trigger/@Decision/@Action/@Outcome 注解定义代理与工作流
- 轻量 LLM facade 可插拔访问 LangChain4j 与 Spring AI（unwrap 机制）
- 基于 CDI 事件的触发与多代理协作
- 含规范文档与 TCK 兼容性测试套件

## 适用场景

- 在 Jakarta EE 运行时中结构化地编写 AI 代理业务逻辑
- 运行时动态调整代理工作流以响应 LLM 交互
- 在本地 Ollama 模型上零成本运行示例代理应用
- 在多个代理间通过事件实现协作编排

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Jakarta Agentic AI project provides a set of vendor-neutral APIs that make
> L4: it easy, consistent, and reliable to build, deploy, and run AI agents on Jakarta
> L32: * Provides a very minimal facade to access more foundational AI capabilities,
> L34:  provides easy, pluggable, and configurable access to existing LLM APIs such as

## 星数曲线

```mermaid
xychart-beta
    title "jakartaee/agentic-ai 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-03", "2026-12-21"]
    y-axis "stars" 40 --> 45
    line [41, 42, 44, 44]
```

2026-11-22 41 → 2026-12-21 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dcaa7d96d04c` · [字段定义](../../DATASET.md)*
