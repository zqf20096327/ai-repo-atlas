# johnsonlee/graphite

⭐ 80 · Kotlin · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/johnsonlee/graphite) · [官网](http://johnsonlee.io/graphite/) · 个人维护 · 中文 README

**为 AI agent 提供可查询代码程序图的静态分析工具**

Graphite 从 JVM 字节码、编译后的 JavaScript 产物和 Swift/Objective-C 项目构建可查询的程序图，节点为程序元素、边为调用与数据流关系，解决代码库超出单个提示窗口时 agent 无法检索聚焦上下文的问题。agent 可通过 MCP 用 Cypher 查询（兼容 openCypher M23），也可经 CLI、HTTP 服务与 Web Explorer 访问。JVM 前端无需源码即可分析应用与第三方依赖；macOS/Linux 提供 Homebrew 安装与 JS 前端按需安装。静态分析覆盖取决于所含制品，反射与动态加载的关系可能无法解析。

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

- 从 JVM 字节码、编译后 JS 产物、Swift/ObjC 构建程序图，JVM 制品无需源码即可分析
- 通过 MCP 以 Cypher 查询，Rust 引擎通过 openCypher M23 TCK 全部 3,897 个场景
- 捕获数据流、调用图、类型层级、注解、资源查找等关系
- 单进程服务 50 图、120M 节点，提供基准测试运行器与 CI 正确性门禁

## 适用场景

- 让 AI agent 查询方法调用关系与常量数据流来调查问题
- 分析 Android APK 与第三方依赖的字节码而无需其源码
- 为 agent 构建聚焦的代码上下文以应对超出提示窗口的代码库

## 场景标签

 · 领域:开发者工具/代码智能

## 证据(README 行号)

> L7: **Structured codebase context for LLMs.** Graphite builds queryable program graphs from JVM bytecode, compiled JavaS
> L32: schema, query the graph with Cypher through MCP, and receive structured results.
> L187: The JVM frontend reads JVM and Android artifacts. Building these graphs

## 星数曲线

```mermaid
xychart-beta
    title "johnsonlee/graphite 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-12-03", "2026-12-07"]
    y-axis "stars" 9 --> 86
    line [15, 30, 31, 32, 37, 54, 76, 77, 78, 79, 80, 80]
```

2026-11-07 15 → 2026-12-07 80（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e643bd65302d` · [字段定义](../../DATASET.md)*
