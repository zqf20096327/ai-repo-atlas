# paiml/sovereign-ai-stack-book

⭐ 15 · Makefile · MIT · 推送 2026-12-25 · [GitHub](https://github.com/paiml/sovereign-ai-stack-book) · [官网](https://paiml.github.io/sovereign-ai-stack-book/) · 组织维护

**面向组织的纯 Rust 主权 AI 系统构建教程书（23 章）**

以 EXTREME TDD 方式编写的 mdBook 电子书，讲解 Pragmatic AI Labs 的主权 AI 与可信计算方案，覆盖 23 章 6 部分：确定性计算、BFT、Rust ML 组件（trueno/aprender/realizar/entrenar 等）、转译器与基础设施，并对应 EU AI Act 第 10、13、15 条的可审计实现。所有声明通过可本地执行的代码示例验证：git clone 后 make test 即可复现。前置依赖 Rust 1.75+、cargo-nextest 与 mdBook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全部声明可通过 git clone → make test 本地复现
- 23 章 6 部分覆盖 Rust ML 栈、转译器与基础设施组件
- 针对 EU AI Act Articles 10/13/15 提供可审计代码
- Linux/macOS/Windows x86_64 平台支持说明

## 适用场景

- 需要 EU 合规 AI 系统方案的工程团队学习参考
- 用纯 Rust 构建 ML 基础设施时查找组件与章节示例
- 通过运行测试与基准验证书中技术声明

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5:  EXTREME TDD guide to building EU-compliant AI systems in pure Rust — every claim scientifically reproducible
> L21: This book documents the **Sovereign AI Stack**, a complete pure-Rust ecosystem for organizations requiring full con

## 星数曲线

```mermaid
xychart-beta
    title "paiml/sovereign-ai-stack-book 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6376dada548d` · [字段定义](../../DATASET.md)*
