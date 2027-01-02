# johnsonlee/graphite

⭐ 81 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/johnsonlee/graphite) · [官网](http://johnsonlee.io/graphite/) · 个人维护 · 中文 README

**为 AI agent 提供可查询的程序图：让 LLM 结构化理解代码库**

Graphite 从 JVM 字节码、编译后 JavaScript 产物、Swift/Objective-C 项目构建可查询的程序图，节点为程序元素、边为调用与数据流等关系；agent 通过 MCP 用 Cypher 查询图，也可经 CLI 与 Web Explorer 访问同一图。JVM 前端无需源码即可分析应用与第三方依赖；生产部署单进程支持 50 图 1.2 亿节点。限制：图为静态分析产物，反射与动态加载可能留下未解析的关系；图保存后为只读。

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

- 从编译产物构建程序图，无需源码即可分析 JVM 与 Android 依赖
- 通过 MCP 以 Cypher 查询，支持 graphite 与 opencypher-m23 两种方言
- 生产规模：单进程 50 图 120M 节点，默认 8GB 内存
- CLI、HTTP 服务与 Web Explorer 访问同一程序图

## 适用场景

- 让 AI agent 查询方法调用关系、常量数据流等代码问题
- 无源码情况下分析第三方 JAR 依赖的调用结构
- 调查功能开关：哪些常量流入 flag API、哪些方法包含调用点
- 静态分析 Android APK、JS 编译产物或 Swift 工程生成知识图

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: **Structured codebase context for LLMs.** Graphite builds queryable program graphs from JVM bytecode, compiled JavaS
> L32: schema, query the graph with Cypher through MCP, and receive structured results.

## 星数曲线

```mermaid
xychart-beta
    title "johnsonlee/graphite 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-02"]
    y-axis "stars" 79 --> 82
    line [80, 81, 81]
```

2026-12-04 80 → 2027-01-02 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `3980ae042408` · [字段定义](../../DATASET.md)*
