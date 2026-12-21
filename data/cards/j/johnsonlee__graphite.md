# johnsonlee/graphite

⭐ 80 · Kotlin · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/johnsonlee/graphite) · [官网](http://johnsonlee.io/graphite/) · 个人维护 · 中文 README

**为 LLM/Agent 提供可查询程序图的 JVM 代码分析工具**

Graphite 从 JVM 字节码、编译后的 JavaScript 产物及 Swift/Objective-C 项目构建程序图（节点为程序元素、边为调用/数据流等关系），AI agent 可通过 MCP 用 Cypher 查询，也可经 CLI 或 Web Explorer 访问。JVM 前端直接从字节码分析，无需源码；支持反向切片、调用图、类型层级等关系。README 标注局限：图为静态分析，反射与动态加载可能留下未解析关系。提供 Homebrew 安装与本地快速上手示例。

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

- 从字节码构建程序图，无需源码即可分析应用与第三方依赖
- 通过 MCP 以 Cypher 查询图，同一图支持 CLI 与 Web Explorer
- 支持 JVM/Android、编译后 JS 产物、Swift/Objective-C 三类前端
- 生产部署单进程服务 50 个图、120M 节点，默认内存 8 GB

## 适用场景

- 让 AI agent 回答“哪些常量到达此参数”“谁调用了此方法”等跨文件代码问题
- 在代码库超出单次 prompt 容量时为 agent 检索聚焦的上下文
- 分析 APK 或 fat JAR 中的反射注册与配置键读取位置

## 场景标签

 · 领域:开发者工具/代码智能

## 证据(README 行号)

> L7: **Structured codebase context for LLMs.** Graphite builds queryable program graphs from JVM bytecode, compiled JavaS
> L32: schema, query the graph with Cypher through MCP, and receive structured results.

## 星数曲线

```mermaid
xychart-beta
    title "johnsonlee/graphite 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-21"]
    y-axis "stars" 78 --> 81
    line [79, 80, 80]
```

2026-11-22 79 → 2026-12-21 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `094e26ba2e42` · [字段定义](../../DATASET.md)*
