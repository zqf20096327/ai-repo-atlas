# fabrikt-io/fabrikt

⭐ 301 · Kotlin · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/fabrikt-io/fabrikt) · [官网](https://try.fabrikt.io) · 组织维护

**从 OpenAPI 3 规范生成 Kotlin 代码的工具**

Fabrikt 读取 OpenAPI 3 规范或 JSON Schema 文档（draft-04 至 2020-12），生成 Kotlin 数据类，支持空安全、密封类、多态等建模特性，并为 OkHttp、OpenFeign、Ktor、Spring、Micronaut 等框架生成 HTTP 客户端与控制器。可通过 CLI 可执行 jar、Gradle 任务/插件、Maven 插件或 Docker 镜像运行，并可集成进构建工具以保持契约与代码一致。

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

- 从 OpenAPI 3 或 JSON Schema 文档生成 Kotlin 数据类（Jackson/kotlinx.serialization）
- 生成 OkHttp、OpenFeign、Ktor、Spring HTTP Interface 客户端
- 生成 Spring MVC、Micronaut、Ktor 服务端控制器
- 支持 CLI jar、Gradle/Maven 插件与 Docker 镜像多种运行方式

## 适用场景

- 根据团队 OpenAPI 契约生成 Kotlin 客户端与服务端骨架
- 把代码生成集成进 Gradle/Maven 构建以同步 API 演进
- 从 JSON Schema 或 Nakadi EventType 清单生成模型类

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: # Fabrikt `/ˈfa-brikt/` - Kotlin code from OpenAPI 3
> L11: This library was built to take advantage of the complex modeling features available in OpenAPI 3. It generates Kotl
> L79: The library can be used in a variety of ways, including as a command line tool, a Gradle task, or a Maven plugin.

## 星数曲线

```mermaid
xychart-beta
    title "fabrikt-io/fabrikt 星数(近 7 点)"
    x-axis ["2026-11-11", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-10"]
    y-axis "stars" 294 --> 302
    line [295, 296, 298, 297, 299, 301, 301]
```

2026-11-11 295 → 2026-12-10 301（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ccef6f47fbb5` · [字段定义](../../DATASET.md)*
