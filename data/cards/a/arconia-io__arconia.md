# arconia-io/arconia

⭐ 208 · Java · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/arconia-io/arconia) · [官网](https://docs.arconia.io) · 组织维护

**Spring Boot 增强框架：提升开发体验与云原生能力**

面向 Java/Spring Boot 企业的模块化工具集，按需添加依赖即可获得开发体验增强与云原生模式：Dev Services 通过容器自动启动并连接数据库/消息代理，提供 Dev UI 开发态界面、Bootstrap 模式与配置文件自动激活。云原生侧提供 OpenTelemetry 可观测性、OpenFeature 特性开关；企业特性含多租户、多数据库支持，以及基于 Docling 的文档解析用于 AI 管道。以 Maven Central 发布，Apache 2.0 许可，尚未发布首个稳定版。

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

- Dev Services：零代码零配置自动启动并连接容器化依赖服务
- 统一 OpenTelemetry 可观测性与生成式 AI 语义约定（OpenInference/OpenLLMetry/Langfuse 等）
- OpenFeature 特性开关与 Web/数据/安全多租户支持
- Docling 文档结构化提取，用于 AI 管道

## 适用场景

- 为现有 Spring Boot 应用引入开箱即用的可观测性与特性开关
- 开发测试时自动管理数据库、消息代理等容器依赖
- 构建服务多租户的企业应用
- 从 PDF/Office 文档提取结构化内容供 AI 管道使用

## 场景标签

`LLM 可观测性` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L7:  Arconia is a modular toolkit for Spring Boot. Pick what you need and add it one dependency at a time,
> L20: Spring Boot made production readiness the default. Arconia does the same for development, and takes production furt
> L60: - **Docling.** AI-powered document processing, extracting structured content from PDFs, Office files, and HTML docu

## 星数曲线

```mermaid
xychart-beta
    title "arconia-io/arconia 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 200 --> 209
    line [201, 202, 204, 205, 207, 208]
```

2026-11-22 201 → 2026-12-21 208（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0612e8e75c43` · [字段定义](../../DATASET.md)*
