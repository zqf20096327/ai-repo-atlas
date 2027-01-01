# arconia-io/arconia

⭐ 215 · Java · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/arconia-io/arconia) · [官网](https://docs.arconia.io) · 组织维护

**Spring Boot 模块化工具包：开发体验与云原生特性按需引入**

面向 Spring Boot 开发者的模块化工具包，以逐个依赖的方式集成到新建或已有应用。功能分三块：开发体验（Bootstrap 模式与 Profiles、Dev Services 容器自动启动、开发模式 Web UI）、云原生开发（基于 Micrometer/OpenTelemetry 的统一可观测性、OpenFeature 特性开关）、企业特性（多租户、AI 文档处理 Docling、补充 Spring Data 未覆盖的数据访问、自维护的 Testcontainers 模块）。通过 Maven Central 发布，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Dev Services：开发/测试时自动以容器启动数据库、消息代理并完成连接，零代码零配置
- 一个依赖接入 OpenTelemetry 统一日志/指标/追踪，含生成式 AI 语义约定与 Langfuse、Arize Phoenix 等平台集成
- OpenFeature 特性开关与无样板代码的多租户支持
- 提供 Docling 文档处理（PDF/Office/HTML 转结构化内容）与自维护的 Testcontainers 模块

## 适用场景

- Spring Boot 开发中免去手工配置数据库/消息队列等依赖服务
- 给企业应用统一接入可观测性与特性开关
- 为多租户 SaaS 应用减少样板代码
- 在 AI 流水线中从 PDF/Office/HTML 提取结构化内容

## 场景标签

`LLM 可观测性` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L7:  Arconia is a modular toolkit for Spring Boot. Pick what you need and add it one dependency at a time,
> L44: - **Bootstrap Mode and Profiles.** Your application knows whether it's running during development, in tests, or in 
> L51: - **Semantic Conventions.** Telemetry that follows the OpenTelemetry Semantic Conventions, with first-class observa

## 星数曲线

```mermaid
xychart-beta
    title "arconia-io/arconia 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 200 --> 216
    line [201, 202, 204, 205, 207, 208, 210, 212, 213, 214, 215, 215]
```

2026-12-03 201 → 2027-01-01 215（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d6faf436dde4` · [字段定义](../../DATASET.md)*
