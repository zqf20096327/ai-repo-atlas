# GenLang-V/GenDB-V

⭐ 32 · Rust · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/GenLang-V/GenDB-V) · [官网](https://genlang-v.github.io/GenDB-V/) · 组织维护

**给研究者的 AI 生成+形式化验证数据库引擎合成系统**

GenDB-V 面向给定负载与硬件，由 AI agent 编写 Rust 查询/存储代码并用 Verus 与 Z3 做形式化证明（正确性、内存/算术安全、无数据竞争、终止性），只运行通过验证的代码。SQLSpec 固定 SQL 形式语义，agent 不可更改断言。提供引擎合成与模板合成两种模式，含 TPC-H、SEC-EDGAR 等已发布验证 crate 与实验结果。仅测试于 Linux，需 Rust、Python 3.12、Verus、Z3，合成阶段需 Claude Code。采用 PolyForm 非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 编写 Rust 代码与证明，Verus 检查整个 crate
- SQLSpec 形式化固定 SQL 语义，agent 不可更改
- 三种合成结果：鲁棒查询代码、联合存储与查询优化、通用引擎
- 附带已发布验证代码包，可用 gendb import 免费运行

## 适用场景

- 为只读分析负载合成联合存储与查询优化的代码
- 为某查询模板生成对所有参数值都正确的验证包
- 研究 AI 代码合成与形式化验证的结合方法

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  AI-generated, formally verified database engines
> L66: - **An AI agent writes Rust code and its proofs.** It chooses the data layout, the algorithms and the proofs. It tr
> L77: Tested on Linux. You need Rust, Python 3.12, the pinned Verus and Z3, and Claude Code (only to synthesize). Then ru

## 星数曲线

```mermaid
xychart-beta
    title "GenLang-V/GenDB-V 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 23 --> 33
    line [24, 27, 28, 32, 32]
```

2026-12-03 24 → 2027-01-01 32（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc6d02731ae9` · [字段定义](../../DATASET.md)*
