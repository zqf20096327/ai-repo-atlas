# rokoss21/FACET

⭐ 115 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rokoss21/FACET) · [官网](https://github.com/rokoss21/FACET) · 个人维护

**为 AI 提示词编排提供的确定性标记语言及 Python 工具**

FACET 是一种面向 AI 提示编写、管理与执行的标记语言：作者写 .facet 文件，经解析器展开导入、解析变量、应用条件、校验类型并执行 lens 纯变换管线，编译为单一规范化 JSON，消除 YAML 式歧义。v1.1 引入模块化 @import、@vars 变量、@var_types 静态类型、条件包含与沙箱安全模型。本仓库保留 v1.1 草案语法与 facet-lang Python 包，用于维护既有文档；新项目被指向 2.1.3 生产语言与 Rust 编译器。需 Python ≥ 3.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- .facet 文件编译为单一 canonical JSON，键序稳定、结果确定
- @output 契约对模型响应强制 JSON Schema
- @import/@vars/@var_types/if 的编译期机制与沙箱 lens 管线
- 提供 FCAET 系统提示文件帮助 LLM 生成合法 .facet 文档

## 适用场景

- 企业提示词需要输出契约以稳定下游管道
- 多环境（dev/staging/prod）提示词编排复用同一来源
- Agent 管道中通过 @import 共享提示片段库
- 以种子随机生成可复现的 A/B 提示变体

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L32: **FACET** is a markup language for authoring, managing, and executing instructions for AI systems. It merges the **
> L34: Every FACET document compiles to a **single canonical JSON** — no YAML-style ambiguity, no hidden magic. Version **
> L72: > FACET combines the **readability of config** with the **guarantees of a DSL** that’s purpose-built for AI orchest

## 星数曲线

```mermaid
xychart-beta
    title "rokoss21/FACET 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 114 --> 116
    line [115, 115]
```

2026-12-31 115 → 2027-01-01 115（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8aad1f70ba82` · [字段定义](../../DATASET.md)*
