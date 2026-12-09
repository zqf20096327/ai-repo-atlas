# com-vitthalmirji/toon4s

⭐ 32 · Scala · MIT · 推送 2026-11-04 · [GitHub](https://github.com/com-vitthalmirji/toon4s) · [官网](https://toonformat.dev) · 个人维护

**JVM 上的 TOON 序列化库：压缩 LLM 提示词中的 JSON 数据**

toon4s 是 Token-Oriented Object Notation（TOON）在 JVM 上的 Scala 实现，TOON 是一种混合 YAML 缩进与 CSV 表头风格的 LLM 友好数据格式，README 声称相对 JSON 可节省 30-60% token 且保持 JSON 兼容。提供 Scala/Java 双 API（Encoder/Decoder、JToon4s）、CLI（编码/解码、--stats 统计 token、--optimize 选择分隔符、多种 tokenizer）、流式 visitor 与 Strict/Lenient 两种校验模式。面向在 JVM/Scala 项目中向 LLM 传递结构化数据的开发者。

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

- JSON 与 TOON 双向编解码，保持 JSON 兼容
- CLI 内置 --stats token 统计与 --optimize 分隔符选择，支持 cl100k/o200k/p50k/r50k tokenizer
- 零依赖核心（491KB JAR），提供流式 visitor 与 Jackson/Circe/Play JSON 的 TreeWalker 适配
- Scala 3 派生 Encoder/Decoder，Java 通过 JToon4s 使用

## 适用场景

- 在 LLM 提示词中传递结构化订单/列表数据以减少 token 消耗
- 用数组表头做行数校验，验证模型返回的数据完整性
- 在 CI/CD 中用 --stats 跟踪 token 节省情况
- 处理大规模数据的编码/修复（如 Spark 流水线）

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: of Token-Oriented Object Notation (TOON),
> L13: a compact, LLM-friendly data format that blends YAML-style indentation with CSV-like tabular efficiency.
> L14: **Save 30-60% on LLM token costs** while maintaining full JSON compatibility.

## 星数曲线

```mermaid
xychart-beta
    title "com-vitthalmirji/toon4s 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-10 32 → 2026-12-09 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9f02efd83a11` · [字段定义](../../DATASET.md)*
