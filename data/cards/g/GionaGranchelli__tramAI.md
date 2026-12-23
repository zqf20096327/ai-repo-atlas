# GionaGranchelli/tramAI

⭐ 35 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/GionaGranchelli/tramAI) · [官网](https://tramai.dev) · 个人维护

**面向 JVM 团队的治理式 AI 工作流运行时**

TramAI 是 Kotlin 编写的 JVM 运行时，将模型调用、工具授权、人工审批、数据分类路由、持久化恢复与审计证据作为一等运行时能力，而非散落在应用代码中。开发者以类型化接口声明 AI 服务，通过 Maven Central 引入 BOM 与运行时/Provider 模块，可选集成 Spring Boot，按需组合治理能力，无需强制托管控制平面。示例可在无模型凭据下确定性运行；README 明确声明 0.7.x 仅维护修复、主权运行时 1.0 API 尚未提供、不声明合规认证与各部署的生产就绪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 类型化 AI 契约：接口声明、结构化输出、schema 生成与确定性测试
- 运行时策略引擎：未配置白名单的工具/模型/Provider 默认拒绝
- 人工审批生命周期：挂起/恢复、幂等与重放安全、持久化证据
- Provider 适配器覆盖 Ollama、OpenAI 兼容 API、Anthropic、Bedrock 等

## 适用场景

- 构建需要审批门控与审计留痕的企业 AI 工作流
- 按数据分类与信任策略在本地/受信 Provider 之间路由
- 以 JVM 类型化接口替代手写 prompt 组装
- 需要重放安全与证据导出的高风险操作场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: TramAI is a **Kotlin-first JVM runtime for governed AI workflows**, combining typed AI contracts with runtime policy
> L126: - **Core runtime** — typed services, engine, structured output, testing
> L127: - **Provider adapters** — Ollama, OpenAI-compatible APIs, Anthropic, Azure OpenAI, Bedrock, Gemini, DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "GionaGranchelli/tramAI 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-12", "2026-12-23"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-24 34 → 2026-12-23 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7dcd8447fa83` · [字段定义](../../DATASET.md)*
