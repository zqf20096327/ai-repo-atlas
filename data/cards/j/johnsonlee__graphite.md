# johnsonlee/graphite

⭐ 80 · Kotlin · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/johnsonlee/graphite) · [官网](http://johnsonlee.io/graphite/) · 个人维护 · 中文 README

**为 AI agent 提供可查询代码程序图的 MCP 工具**

Graphite 从 JVM/Android 字节码、编译后的 JavaScript 产物及 Swift/Objective-C 项目构建程序图（节点为程序元素、边为调用与数据流关系），供 AI agent 通过 MCP 用 Cypher 查询，也可经 CLI 与 Web Explorer 访问。JVM 前端无需源码即可分析应用与第三方依赖；支持 openCypher M23 方言并通过官方 TCK 3,897 项场景。部署侧提供 Homebrew 安装、Rust 后端服务器（默认 8 GB 内存）与 Docker 镜像。反射与动态加载可能留下未解析的关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从编译字节码构建程序图，无需源码即可分析应用与第三方依赖
- 支持通过 MCP 以 Cypher 查询图，另提供 CLI 与 Web Explorer 访问
- JVM/JS/Apple 三个前端，JS 前端内置 Bun 运行时无需另装 Node/npm
- 原生 Rust 引擎通过 openCypher M23 TCK 全部 3,897 项场景

## 适用场景

- 让 AI agent 查询方法调用关系、常量数据流与类型层级
- 分析没有源码的 APK/JAR 依赖的类关系
- 在 LLM 上下文放不下整个代码库时提供结构化上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Structured codebase context for LLMs.** Graphite builds queryable program graphs from JVM bytecode, compiled JavaS
> L32: schema, query the graph with Cypher through MCP, and receive structured results.

## 星数曲线

```mermaid
xychart-beta
    title "johnsonlee/graphite 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-12-03", "2026-12-04"]
    y-axis "stars" 9 --> 86
    line [15, 30, 31, 32, 37, 54, 76, 77, 78, 79, 80, 80]
```

2026-11-01 15 → 2026-12-04 80（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `66ffa8f82fb2` · [字段定义](../../DATASET.md)*
