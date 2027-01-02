# GionaGranchelli/tramAI

⭐ 35 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/GionaGranchelli/tramAI) · [官网](https://tramai.dev) · 个人维护

**面向开发团队的 JVM 受治理 AI 工作流运行时**

Kotlin-first 的 JVM 运行时，把模型调用、工具使用、审批、数据处理、路由、重放安全与审计作为运行时一等能力。提供类型化 AI 契约（结构化输出、schema 生成、确定性测试）、策略引擎（未配置白名单时默认拒绝未知工具/模型/提供商）、持久化审批生命周期、按数据与信任策略路由提供商区域，以及证据导出与 outbox 恢复。以 Maven Central 发布 BOM 与模块，支持 Standalone 与 Spring Boot 集成，无需托管控制平面。目标 JVM 21+，项目处于 0.7.x 增量发布阶段，未声明生产就绪或合规认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 类型化契约：JVM 接口定义 AI 服务，结构化输出与 schema 生成
- 运行时治理：策略引擎默认拒绝未知工具、模型与提供商
- 持久化人工审批：挂起/恢复、幂等与重放安全的延续执行
- 审计证据：篡改可检测的审计记录、证据导出与 outbox 恢复

## 适用场景

- 企业内对模型调用与敏感操作做策略控制与人工审批
- 按数据分类将请求路由到本地或受信提供商区域
- 为 AI 工作流生成可重建执行的审计证据
- 在 JVM/Spring Boot 技术栈中以类型化方式接入 LLM

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: TramAI is a **Kotlin-first JVM runtime for governed AI workflows**, combining typed AI contracts with runtime policy
> L121: |Decide between TramAI, Spring AI, and LangChain4j|JVM AI Framework Comparison|
> L127: - **Provider adapters** — Ollama, OpenAI-compatible APIs, Anthropic, Azure OpenAI, Bedrock, Gemini, DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "GionaGranchelli/tramAI 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-12", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-04 34 → 2027-01-02 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0ba8464d8304` · [字段定义](../../DATASET.md)*
