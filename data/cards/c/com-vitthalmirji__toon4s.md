# com-vitthalmirji/toon4s

⭐ 34 · Scala · MIT · 推送 2026-12-24 · [GitHub](https://github.com/com-vitthalmirji/toon4s) · [官网](https://toonformat.dev) · 个人维护

**给 JVM 开发者的 LLM 友好数据格式 TOON 的 Scala 实现库**

TOON（Token-Oriented Object Notation）的 Scala 实现库，提供 JSON 与 TOON 之间的编码/解码，格式采用 YAML 式缩进加类 CSV 表头以压缩 LLM 提示中的 token 数量（README 声称可节省 30-60%）。核心零依赖、纯函数式设计，支持 Scala 3 派生与 Java/Kotlin 调用，附 CLI（含 token 统计、分隔符优化、JSON 修复），面向在 JVM 技术栈中向 LLM 传递结构化数据的开发者。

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

- JSON↔TOON 编解码，兼容 toon-format v3.3 规范
- Scala 3 Encoder/Decoder 派生，并提供 Java API（JToon4s）
- CLI 支持 --stats token 计数与 --optimize 分隔符优化
- 流式 visitor 遍历与 LLM 输出 JSON 修复

## 适用场景

- 把结构化数据压缩后放进 LLM 提示以降低 token 成本
- 校验 LLM 返回的 TOON 数据（行数/表头核对）
- 在 Spark/流式场景下批量转换大表数据为 TOON

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: `toon4s` is the idiomatic Scala implementation
> L12: of Token-Oriented Object Notation (TOON),
> L13: a compact, LLM-friendly data format that blends YAML-style indentation with CSV-like tabular efficiency.
> L14: **Save 30-60% on LLM token costs** while maintaining full JSON compatibility.

## 星数曲线

```mermaid
xychart-beta
    title "com-vitthalmirji/toon4s 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34]
```

2026-11-26 32 → 2026-12-25 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4c68c05eb840` · [字段定义](../../DATASET.md)*
