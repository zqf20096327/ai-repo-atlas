# arconia-io/arconia

⭐ 210 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/arconia-io/arconia) · [官网](https://docs.arconia.io) · 组织维护

**Spring Boot 企业应用的模块化增强工具集**

Arconia 是以独立依赖形式添加到 Spring Boot 应用上的模块化框架，覆盖三方面：开发体验（引导模式与 Profile 自动激活、容器化 Dev Services、开发模式 Web 界面）、云原生开发（基于 Micrometer/OpenTelemetry 的统一日志/指标/追踪、OpenFeature 功能开关）、企业特性（多租户、扩展数据访问、补充 Testcontainers 模块）。另含 Docling 文档处理模块，可从 PDF、Office、HTML 提取结构化内容供 AI 流水线使用。通过 Maven Central 分发，Apache 2.0 许可。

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

- 按需添加依赖的模块化设计，附 Arconia BOM 管理版本
- Dev Services：开发/测试时自动启动数据库与消息中间件容器
- 生成式 AI 可观测性：OpenTelemetry/OpenInference/OpenLIT/OpenLLMetry/LangSmith/Langfuse 多种语义约定
- 多租户支持覆盖 Web、数据、安全与配置

## 适用场景

- 给现有 Spring Boot 应用接入容器化开发依赖服务
- 统一接入 OpenTelemetry 观测日志、指标与链路
- 为服务多租户的企业应用减少样板代码
- 从 PDF/Office/HTML 提取结构化文本供 AI 流水线使用

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7:  Arconia is a modular toolkit for Spring Boot. Pick what you need and add it one dependency at a time,
> L51: - **Semantic Conventions.** Telemetry that follows the OpenTelemetry Semantic Conventions, with first-class observa
> L60: - **Docling.** AI-powered document processing, extracting structured content from PDFs, Office files, and HTML docu

## 星数曲线

```mermaid
xychart-beta
    title "arconia-io/arconia 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 200 --> 211
    line [201, 202, 204, 205, 207, 208, 210]
```

2026-11-23 201 → 2026-12-22 210（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bc13b4264780` · [字段定义](../../DATASET.md)*
