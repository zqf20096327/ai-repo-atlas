# arconia-io/arconia

⭐ 202 · Java · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/arconia-io/arconia) · [官网](https://docs.arconia.io) · 组织维护

**Spring Boot 增强框架：为 Java 企业应用提供云原生与开发体验扩展**

以 Spring Boot 附加组件形式存在的 Java 框架，模块覆盖 Dev Services（用容器自动配置外部服务）、开发模式 Web UI、OpenTelemetry/Micrometer 统一可观测性、多租户、数据访问扩展与 Testcontainers 模块。AI 相关部分为可插拔的 AI 可观测性语义约定（OpenInference/OpenLIT/OpenLLMetry 等）与基于 Docling 的文档内容抽取。项目处于首个稳定版本开发中，以 Apache 2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Dev Services 自动以容器供给外部服务，支持开发与测试模式
- AI 可观测性语义约定（OpenTelemetry/OpenInference/OpenLIT/OpenLLMetry/LangSmith）
- 开发模式自带 Web UI，可查看配置、日志、Bean 与数据库迁移
- 提供 Langfuse、OpenLIT、Arize Phoenix、Redis 的 Testcontainers 模块

## 适用场景

- 本地开发 Spring Boot 应用时自动搭建依赖的外部服务
- 为含 LLM 组件的应用接入统一日志/指标/追踪观测
- 构建多租户 Java 企业应用

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  An add-on framework for Spring Boot, designed to enhance modern enterprise applications built with Java.
> L20: - **AI Observability.** Pluggable semantic conventions for AI observability, including OpenTelemetry, OpenInference
> L21: - **Docling.** AI-powered document processing, enabling structured content extraction from PDFs, Office files, and 

## 星数曲线

```mermaid
xychart-beta
    title "arconia-io/arconia 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-22", "2026-12-04", "2026-12-11"]
    y-axis "stars" 198 --> 203
    line [199, 201, 202, 202]
```

2026-11-12 199 → 2026-12-11 202（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e7092a217e15` · [字段定义](../../DATASET.md)*
