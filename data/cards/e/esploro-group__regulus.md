# esploro-group/regulus

⭐ 15 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/esploro-group/regulus) · [官网](https://regulus.esploro.group) · 组织维护

**给 Google ADK 金融监管场景补齐合规层：审计、留存、急停等**

Regulus 是面向 Google ADK 的 Java 21 合规层，以 6 个 ADK BasePlugin 形式在 Runner 内提供策略拦截、PII 脱敏、SHA-256 哈希链审计、kill switch、模型风险分级与数据驻留控制；通过 regulus-server 本地 HTTP 控制面让 ADK Python 代理复用同一套控制。内置 10 个法规 profile（EU AI Act、GDPR、DORA、FCA SYSC 等）与 6 个治理框架目录，并提供 CLI、Gradle 插件与 GRC 证据适配器（ServiceNow IRM、OneTrust 等）。项目 pre-1.0，未发布到 Maven Central，需从源码构建；部分设计（RFC 9421 签名、逐事件签名）尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个法规 profile 与 6 个治理框架目录及 SoA 生成器
- 6 个 ADK 插件：策略、隐私、审计、kill switch、模型风险、驻留
- SHA-256 哈希链审计事件与离线验证器 regulus audit verify
- regulus-server 通过本地 HTTP API 为 ADK Python 提供同一套控制

## 适用场景

- 为受 FCA/PRA/DORA 监管的 ADK 代理补齐审计链与留存策略
- 按 EU AI Act / GDPR profile 对代理调用做策略拦截与 PII 脱敏
- 面向 ISO 42001 认证准备生成治理框架证据与覆盖矩阵
- 多租户多司法辖区部署中统一管理模型风险与数据驻留

## 场景标签

 · 领域:AI 治理与合规基础设施

## 证据(README 行号)

> L12: Regulus is a Java 21 compliance layer for Google's Agent Development Kit (ADK): regulation
> L14: and ADK plugins for policy, privacy, audit, kill switch, model risk and data residency. The
> L111: ADK ships a capable AI agent runtime. **It doesn't ship the audit trail

## 星数曲线

```mermaid
xychart-beta
    title "esploro-group/regulus 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-31 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `186a69781643` · [字段定义](../../DATASET.md)*
