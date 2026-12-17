# fabrikt-io/fabrikt

⭐ 300 · Kotlin · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/fabrikt-io/fabrikt) · [官网](https://try.fabrikt.io) · 组织维护

**从 OpenAPI 3 规范生成 Kotlin 数据类与 HTTP 客户端/控制器代码**

面向使用 Kotlin 的后端开发者的代码生成工具：读取 OpenAPI 3 规范或 JSON Schema 文档（draft-04 至 2020-12），生成带 Jackson 或 Kotlinx.serialization 注解的数据类，并可为 OkHttp、OpenFeign、Ktor、Spring、Micronaut 等框架生成客户端接口与控制器。可作为可执行 jar 的命令行工具运行，或通过 Gradle/Maven 插件集成到构建流程以保证契约与代码一致；另提供在线 Playground 与 Docker 镜像。限制包括部分 JSON Schema 关键字被丢弃、Kubernetes CRD 转换不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Jackson 与 Kotlinx.serialization 两种注解的 data classes 生成
- 支持密封类、多态（@JsonSubTypes）与 GraalVM Native Reflection Registration
- 可直接从 JSON Schema（draft-04–2020-12）及 Nakadi EventType 内嵌 schema 生成模型
- 提供 CLI 可执行 jar、Gradle/Maven 插件与 Docker 镜像多种使用方式

## 适用场景

- 从现有 OpenAPI 3 规范批量生成 Kotlin API 客户端与服务端控制器
- 在 CI/CD 中通过 Docker 镜像运行代码生成保持契约与代码同步
- 从 JSON Schema 或 Nakadi EventType 清单生成 Kotlin 数据模型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: # Fabrikt `/ˈfa-brikt/` - Kotlin code from OpenAPI 3
> L12: This library was built to take advantage of the complex modeling features available in OpenAPI 3. It generates Kotl
> L37: Fabrikt is a code generation tool rather than a runtime library. Use the Gradle Plugin or Maven Plugin for build in

## 星数曲线

```mermaid
xychart-beta
    title "fabrikt-io/fabrikt 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-17"]
    y-axis "stars" 294 --> 302
    line [295, 296, 298, 297, 299, 301, 300, 300]
```

2026-11-18 295 → 2026-12-17 300（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `7c0de0191f53` · [字段定义](../../DATASET.md)*
