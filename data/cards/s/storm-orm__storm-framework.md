# storm-orm/storm-framework

⭐ 14 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/storm-orm/storm-framework) · [官网](https://orm.st) · 组织维护

**面向 Kotlin/Java 开发者的类型安全 SQL-first ORM**

面向 Kotlin 2.0+ 与 Java 21+ 的 ORM：实体为不可变 data class/record，编译期生成元模型与类型检查，查询以编译期 DSL 与 SQL 模板表达，无代理、无懒加载、无持久化上下文，实体图单查询加载。模块化发布，提供 Spring Boot/Ktor starter 与 Micrometer 集成，支持 7 种数据库方言及任何 JDBC 兼容库。特色是 Agentic Coding 支持：CLI 一条命令为编码 agent 安装规则与技能，可选启动本机只读 MCP server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不可变 data class/record 实体，编译期元模型与类型安全查询
- Agentic Coding：npx @storm-orm/cli init 为 Claude Code/Cursor 等安装规则、技能与可选只读 MCP server
- 支持 PostgreSQL/MySQL/MariaDB/Oracle/SQL Server/SQLite/H2 方言及任意 JDBC 数据库
- 提供 Spring Boot/Ktor starter、GraalVM native image 示例与 Flow/Stream 批量流式处理

## 适用场景

- Kotlin/Java 后端项目中做类型安全的数据库访问
- 从 JPA/Hibernate 迁移到 SQL-first 的 ORM
- 在 Spring Boot 或 Ktor 服务中集成 ORM 与指标追踪
- 让编码 agent 基于项目 schema 生成并自校验数据库代码

## 场景标签

 · 领域:开发工具/数据库访问

## 证据(README 行号)

> L11: **Storm is the type-safe, SQL-first ORM for Kotlin 2.0+ and Java 21+, built for agentic coding and performance.** I
> L169: It installs Storm's rules and skills for Claude Code, Cursor, GitHub Copilot, Windsurf and Codex. An existing `CLA
> L268: Storm targets Kotlin 2.0+ and Java 21+, and runs on JDK 21 or later. See String Templates for how SQL templates wo

## 星数曲线

```mermaid
xychart-beta
    title "storm-orm/storm-framework 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5074ec103e3f` · [字段定义](../../DATASET.md)*
