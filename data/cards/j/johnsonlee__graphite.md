# johnsonlee/graphite

⭐ 80 · Kotlin · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/johnsonlee/graphite) · [官网](http://johnsonlee.io/graphite/) · 个人维护 · 中文 README

**为 AI agent 提供可查询代码程序图的 MCP 工具**

Graphite 从 JVM 字节码、编译后 JavaScript 产物及 Swift/Objective-C 项目构建程序图：节点为程序元素，边为调用、数据流等关系，agent 通过 MCP 用 Cypher 查询图获取结构化上下文，同一图也可经 CLI 与 Web Explorer 访问。JVM 前端直接分析编译产物，无需源码。生产部署单进程服务 50 个图、1.2 亿节点，默认内存 8 GB；原生 Rust 引擎通过 openCypher M23 TCK 全部 3,897 个场景。静态分析对反射与动态加载场景存在覆盖限制。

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

- 从编译产物构建程序图，无需被分析项目的源码
- 通过 MCP 以 Cypher 查询，支持 graphite 与 opencypher-m23 两种方言
- Rust 引擎通过 openCypher M23 TCK 全部 3,897 个场景
- 单进程支持 50 个图、1.2 亿节点，默认内存 8 GB

## 适用场景

- 让 AI agent 查询方法调用关系、常量数据流与类型层级获取代码上下文
- 分析 Android APK 与第三方依赖字节码而不检出源码
- 通过 Web Explorer 浏览大规模代码库的类关系图

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L7: **Structured codebase context for LLMs.** Graphite builds queryable program graphs from JVM bytecode, compiled JavaS
> L32: schema, query the graph with Cypher through MCP, and receive structured results.
> L131: After installing Graphite and JDK 17 or newer:

## 星数曲线

```mermaid
xychart-beta
    title "johnsonlee/graphite 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-03", "2026-12-17"]
    y-axis "stars" 77 --> 81
    line [78, 79, 80, 80]
```

2026-11-18 78 → 2026-12-17 80（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e49d25e349f9` · [字段定义](../../DATASET.md)*
