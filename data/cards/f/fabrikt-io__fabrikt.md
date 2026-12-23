# fabrikt-io/fabrikt

⭐ 301 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/fabrikt-io/fabrikt) · [官网](https://try.fabrikt.io) · 组织维护

**为开发者从 OpenAPI 3 规范生成 Kotlin 代码的工具**

Fabrikt 是一个从 OpenAPI 3 规范生成 Kotlin 代码的工具，生成带 Jackson 或 kotlinx.serialization 注解的数据类，并为 OkHttp、OpenFeign、Ktor、Spring HTTP Interface 等框架生成客户端，为 Spring MVC、Micronaut、Ktor 生成控制器接口。也可直接从 JSON Schema（draft-04 至 2020-12）文档生成模型。通过命令行 jar、Gradle/Maven 插件或 Docker 镜像运行，可集成到构建流程以保持契约与代码同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OpenAPI 3 规范或 JSON Schema 文档生成 Kotlin 数据类
- 生成 OkHttp/OpenFeign/Ktor/Spring HTTP Interface 客户端与 Spring/Micronaut/Ktor 控制器
- 支持 Gradle 插件、Maven 插件、CLI 可执行 jar、JBang 与 Docker 镜像多种运行方式
- 支持密封类、多态、空安全等 Kotlin 建模特性与 GraalVM 原生反射注册

## 适用场景

- 把 API 契约集成到 Gradle/Maven 构建，保证规范与代码一致
- 从 OpenAPI 3 规范生成带 Jackson 或 kotlinx.serialization 注解的模型类
- 为指定框架生成 HTTP 客户端接口与服务端控制器接口
- 在 CI/CD 流水线中用 Docker 镜像运行代码生成

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: This library was built to take advantage of the complex modeling features available in OpenAPI 3. It generates Kotl
> L37: Fabrikt is a code generation tool rather than a runtime library. Use the Gradle Plugin or Maven Plugin for build in
> L80: The library can be used in a variety of ways, including as a command line tool, a Gradle task, or a Maven plugin.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bab4fa716575` · [字段定义](../../DATASET.md)*
