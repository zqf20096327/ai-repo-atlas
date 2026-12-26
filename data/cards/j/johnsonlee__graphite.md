# johnsonlee/graphite

⭐ 81 · Kotlin · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/johnsonlee/graphite) · [官网](http://johnsonlee.io/graphite/) · 个人维护 · 中文 README

**为 AI agent 提供可查询代码程序图的 MCP 工具**

Graphite 从 JVM 字节码、编译后的 JavaScript 产物、Swift/Objective-C 项目构建程序图（节点为程序元素，边为调用与数据流关系），通过 MCP、CLI、HTTP 与 Web Explorer 以 Cypher 查询输出结构化结果，使 agent 无需读取全部源文件即可获取聚焦上下文。支持 openCypher M23 双方言、跨图查询与 Rust 后端常驻服务；依赖 JDK 17+ 分析 JVM 制品，反射与动态加载的关系可能无法解析。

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
- 通过 MCP/CLI/HTTP 以 Cypher 查询，支持 openCypher M23 方言（通过 3,897 个官方 TCK 场景）
- 生产部署单进程服务 50 个图、1.2 亿节点（默认 8 GB 内存）
- 前端覆盖 JVM/Android APK、编译后 JS/TS 产物、Swift/Objective-C 项目

## 适用场景

- 让编码 agent 回答'哪些常量流入这个 API''谁调用了这个方法'类问题
- 分析没有源码的第三方依赖与 APK
- 在大型多仓库代码库中做跨图静态关系查询
- 为反编译/反射注册等场景提供类字面量与资源引用线索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **Structured codebase context for LLMs.** Graphite builds queryable program graphs from JVM bytecode, compiled JavaS
> L32: schema, query the graph with Cypher through MCP, and receive structured results.
> L57: provides a program-graph foundation, persistent storage, and Cypher/MCP access

## 星数曲线

```mermaid
xychart-beta
    title "johnsonlee/graphite 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-24", "2026-12-26"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 81]
```

2026-11-27 79 → 2026-12-26 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `171c3387fafe` · [字段定义](../../DATASET.md)*
