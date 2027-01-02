# com-vitthalmirji/toon4s

⭐ 34 · Scala · MIT · 推送 2027-01-01 · [GitHub](https://github.com/com-vitthalmirji/toon4s) · [官网](https://toonformat.dev) · 个人维护

**JVM/Scala 开发者的 TOON 数据格式库：降低 LLM token 消耗**

toon4s 是 Token-Oriented Object Notation（TOON）v3.3 的 Scala 实现：以 YAML 式缩进加 CSV 式表头的格式对数据进行编码/解码，宣称在保持 JSON 兼容的同时降低 30-60% 的 token 消耗。提供 Scala 3/2.13 类型化 API、Scala 3 derivation、Java 接口 JToon4s、零依赖核心（491KB JAR）、CLI（含 --stats token 统计与 --optimize 分隔符选择）、流式访问器与 Strict/Lenient 校验模式；通过 sbt/Maven/Gradle/Mill/scala-cli 分发，目标用户为 JVM 上的 LLM 应用开发者。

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

- TOON v3.3 格式的 Scala/JVM 实现，与 TS 版 toon 和 Java 版 JToon 保持一致
- 提供库 API 与 CLI：--stats 统计 token、--optimize 自动选择分隔符
- Toon.checkRows 校验模型返回的行数是否与表头声明一致
- 支持 Scala 3 derivation、Java 集合接入，核心零依赖

## 适用场景

- 在 LLM 提示词中以 TOON 格式传递表格数据以减少 token
- 校验模型返回数据的行数完整性（截断检测）
- 在 JVM 项目中对 JSON 与 TOON 做互转
- 用 CLI 在 CI 中统计 token 节省量

## 场景标签

 · 领域:开发者工具/数据序列化

## 证据(README 行号)

> L11: `toon4s` is the idiomatic Scala implementation
> L12: of Token-Oriented Object Notation (TOON),
> L13: a compact, LLM-friendly data format that blends YAML-style indentation with CSV-like tabular efficiency.
> L14: **Save 30-60% on LLM token costs** while maintaining full JSON compatibility.

## 星数曲线

```mermaid
xychart-beta
    title "com-vitthalmirji/toon4s 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-12-04 32 → 2027-01-02 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `72cb79de4b7c` · [字段定义](../../DATASET.md)*
