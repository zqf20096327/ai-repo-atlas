# com-vitthalmirji/toon4s

⭐ 34 · Scala · MIT · 推送 2026-12-27 · [GitHub](https://github.com/com-vitthalmirji/toon4s) · [官网](https://toonformat.dev) · 个人维护

**JVM 上的 TOON 数据格式库，降低 LLM 提示词 token 开销**

Scala 实现的 Token-Oriented Object Notation（TOON）库，一种兼顾 JSON 兼容性、以缩进+表头表达结构的紧凑数据格式，声称可降低 LLM token 成本。提供 Encoder/Decoder（Scala 3 derivation 与 Scala 2.13 typeclass）、Java 入口 JToon4s、内置 CLI（编码/解码、--stats token 统计、--optimize 分隔符选择、strict/lenient 两种校验模式），并给出在 LLM 提示词中嵌入 TOON 载荷与校验模型回输出的用法说明。通过 Maven Central 分发，支持 sbt/Maven/Gradle/Mill/scala-cli。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 与 TOON 双向编码/解码，Scala/Java API 均可用
- CLI 提供 --stats token 计数与 --optimize 分隔符优化
- Strict/Lenient 两种校验模式用于 LLM 输出的容错解码
- 零依赖核心 JAR，兼容 Java 21 虚拟线程

## 适用场景

- 把大量结构化数据以更少 token 塞进 LLM 提示词
- 在 JVM 项目中序列化/反序列化 LLM 输入输出数据
- 用表头校验模型返回的数组行数是否一致

## 场景标签

 · 领域:开发者工具/LLM 数据格式

## 证据(README 行号)

> L11: `toon4s` is the idiomatic Scala implementation
> L13: a compact, LLM-friendly data format that blends YAML-style indentation with CSV-like tabular efficiency.

## 星数曲线

```mermaid
xychart-beta
    title "com-vitthalmirji/toon4s 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-28 32 → 2026-12-27 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c2265d964744` · [字段定义](../../DATASET.md)*
