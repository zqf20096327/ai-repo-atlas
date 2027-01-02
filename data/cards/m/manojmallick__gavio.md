# manojmallick/gavio

⭐ 15 · Java · MIT · 推送 2026-12-30 · [GitHub](https://github.com/manojmallick/gavio) · [官网](https://manojmallick.github.io/gavio) · 个人维护

**给生产系统提供 LLM 请求拦截层的 AI 网关库**

Gavio 位于应用与 LLM 提供商之间，请求经 pre/post 拦截器链处理：PII 脱敏与恢复、密钥扫描、提示注入防护、限流、重试、成本追踪、审计日志与策略包。核心为 Gateway + InterceptorChain 的薄内核，审计记录仅存元数据与 SHA-256 哈希并以哈希链防篡改。提供 Python、Java、JavaScript 三语言同构 API，零强制依赖，附 dev 模式 mock provider、CLI、自托管 Control Plane 与 Inspector 可视化。面向需要在生产环境治理 LLM 调用的开发团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PII 脱敏/恢复、审计、重试、成本控制以可组合拦截器实现
- Python/Java/JavaScript 三语言同构 API，零强制依赖
- 审计记录仅存哈希，哈希链可检测篡改
- 可选自托管 Control Plane 与 dev-time Inspector

## 适用场景

- 上线前给 LLM 调用统一加 PII 脱敏与审计
- 按租户/功能追踪模型调用成本并设预算
- 为 LLM 网关对接 OpenTelemetry 观测流水线

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L20: Gavio sits **between your application and any LLM provider**. Every request
> L35: - **Provider-agnostic** — OpenAI, Anthropic, Gemini, Azure, Discovery Engine / Vertex AI Search, OpenRouter, Ollama
> L40: - **Ecosystem integrations** — compatibility matrix, dependency-light metadata helpers, adapter payloads, generated

## 星数曲线

```mermaid
xychart-beta
    title "manojmallick/gavio 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 12, 15, 15]
```

2026-12-21 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e00292896ef9` · [字段定义](../../DATASET.md)*
