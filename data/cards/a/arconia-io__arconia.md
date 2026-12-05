# arconia-io/arconia

⭐ 202 · Java · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/arconia-io/arconia) · [官网](https://docs.arconia.io) · 组织维护

**Spring Boot 附加框架：云原生模式与开发体验增强**

面向 Java 企业应用的 Spring Boot 附加框架，可加入既有 Spring Boot 应用以减少样板代码并采用云原生模式。功能覆盖：通过容器自动供给外部服务的 Dev Services、dev 模式下由应用自身提供的 Dev UI 网页界面、OpenTelemetry+Micrometer 统一日志/指标/追踪、多语义约定的 AI 可观测性（OpenInference/OpenLIT/OpenLLMetry/LangSmith）、基于 Docling 的文档结构化抽取、多租户支持及 Spring Data 扩展。框架尚在向首个稳定版本开发中，以 Apache 2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Dev Services 自动以容器供给外部服务用于本地开发与测试
- AI 可观测性：可插拔 OpenTelemetry/OpenInference/OpenLIT/OpenLLMetry/LangSmith 语义约定
- Docling 文档处理：从 PDF/Office/HTML 抽取结构化内容供 AI 管线使用
- 内置多租户支持（web/数据/安全/配置）

## 适用场景

- 为既有 Spring Boot 应用补充容器化的本地开发与测试服务
- 为使用 Spring AI 的应用接入 AI 可观测性平台
- 构建多租户企业应用
- 在 AI 管线中抽取 PDF/Office/HTML 文档内容

## 场景标签

`LLM 可观测性` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L5:  An add-on framework for Spring Boot, designed to enhance modern enterprise applications built with Java.
> L20: - **AI Observability.** Pluggable semantic conventions for AI observability, including OpenTelemetry, OpenInference

## 星数曲线

```mermaid
xychart-beta
    title "arconia-io/arconia 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-22", "2026-12-04", "2026-12-05"]
    y-axis "stars" 197 --> 203
    line [198, 199, 201, 202, 202]
```

2026-11-02 198 → 2026-12-05 202（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `488b51198be3` · [字段定义](../../DATASET.md)*
