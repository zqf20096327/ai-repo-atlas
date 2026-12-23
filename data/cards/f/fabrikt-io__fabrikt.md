# fabrikt-io/fabrikt

⭐ 301 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/fabrikt-io/fabrikt) · [官网](https://try.fabrikt.io) · 组织维护

**从 OpenAPI 3 规范生成 Kotlin 数据类与 HTTP 客户端/控制器代码**

以 OpenAPI 3 规范（或 JSON Schema 文档）为输入的 Kotlin 代码生成工具，生成带 Jackson 或 kotlinx.serialization 注解的数据类，支持空安全、枚举、密封类、多态等建模特性，并可为 OkHttp、OpenFeign、Ktor、Spring、Micronaut 等框架生成客户端与控制器代码。提供 CLI（可执行 jar）、Gradle/Maven 插件和 Docker 镜像三种使用方式，可集成进构建流程以保持契约与代码一致。运行依赖 Java 环境；KB Kubernetes CRD 转换不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OpenAPI 3 或 JSON Schema（draft-04 至 2020-12）生成 Kotlin 数据类
- 为 OkHttp/OpenFeign/Ktor/Spring/Micronaut 生成客户端与控制器代码
- 提供 CLI、Gradle 插件、Maven 插件与 Docker 镜像
- GraalVM Native 反射注册与 Json Merge Patch 支持

## 适用场景

- 为团队 API 规范批量生成 Kotlin 模型与客户端代码
- 在 CI/构建中集成代码生成，保持契约与代码同步
- 从 JSON Schema 文档生成 Kotlin 数据类

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: This library was built to take advantage of the complex modeling features available in OpenAPI 3. It generates Kotl
> L37: Fabrikt is a code generation tool rather than a runtime library. Use the Gradle Plugin or Maven Plugin for build in

## 星数曲线

```mermaid
xychart-beta
    title "fabrikt-io/fabrikt 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 295 --> 302
    line [296, 298, 297, 299, 301, 300, 301, 301]
```

2026-11-24 296 → 2026-12-23 301（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b3c8a1990220` · [字段定义](../../DATASET.md)*
