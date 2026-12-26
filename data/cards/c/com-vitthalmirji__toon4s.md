# com-vitthalmirji/toon4s

⭐ 34 · Scala · MIT · 推送 2026-12-25 · [GitHub](https://github.com/com-vitthalmirji/toon4s) · [官网](https://toonformat.dev) · 个人维护

**面向 JVM/Scala 的 TOON 格式库，压缩 LLM 提示 token**

TOON（Token-Oriented Object Notation）的 Scala 实现：一种缩进+表头式的紧凑数据格式，与 JSON 双向兼容，用于降低 LLM 提示中的 token 消耗（README 声称节省 30-60%）。提供纯函数式核心库（Scala 3/2.13，含 Java/Kotlin API）、sbt/Maven/Gradle/Mill/scala-cli 安装方式与 CLI（编码/解码、token 统计、分隔符优化）。目标 TOON v3.3 规范，核心零依赖，含 Strict/Lenient 两种解析模式与流式 visitor。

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

- JSON 与 TOON 双向编解码，保持完全 JSON 兼容
- CLI 提供 --stats token 统计与 --optimize 分隔符优化（基于 jtokkit）
- Scala 3 case class 派生 Encoder/Decoder，含 JToon4s Java API
- Strict/Lenient 严格度模式与流式 visitor 处理大规模表格数据

## 适用场景

- 在发给 LLM 的提示中用 TOON 载荷替代 JSON 以减少 token
- 解码并校验 LLM 返回的 TOON 数据（表头行数校验）
- 在 JVM 项目中序列化/反序列化结构化数据
- CI/CD 中度量 token 节省效果

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: `toon4s` is the idiomatic Scala implementation
> L12: of Token-Oriented Object Notation (TOON),
> L13: a compact, LLM-friendly data format that blends YAML-style indentation with CSV-like tabular efficiency.

## 星数曲线

```mermaid
xychart-beta
    title "com-vitthalmirji/toon4s 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-27 32 → 2026-12-26 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c1e31b5880e3` · [字段定义](../../DATASET.md)*
