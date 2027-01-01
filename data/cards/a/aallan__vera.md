# aallan/vera

⭐ 433 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aallan/vera) · [官网](https://veralang.dev/) · 个人维护

**为 LLM 编写而设计的可验证编程语言，编译为 WebAssembly**

Vera 是一门为大型语言模型编写代码而设计的编程语言：无变量名（用 @Int.0 等结构化引用）、强制契约（requires/ensures 由 Z3 静态证明或转为运行时检查）、类型化代数效应（调用 LLM/HTTP 需在签名声明）、编译产物为 WebAssembly。编译诊断面向模型输出修复指令，并支持 LSP 供编辑器与 agent 集成。以 Python 包 veralang 分发，提供 vera check/verify/run 等命令；要求 Python 3.11+，部分老平台因 z3-solver wheel 缺失不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 强制契约机制：SMT 静态证明、不可证明项转为运行时检查并输出反例
- 类型化代数效应行，调用 LLM 或 HTTP 需显式声明
- SQL 注入形态在类型检查层不可编译（E207）
- 编译为 WebAssembly，可在命令行、浏览器或 WASI 0.2 主机运行

## 适用场景

- 让 LLM agent 在可验证语言中生成代码并自动修复诊断
- 构建需要强制契约与效应隔离的小型命令行/Web 服务
- 研究面向机器作者的语言设计与形式化验证结合

## 场景标签

 · 领域:编程语言/形式化验证

## 证据(README 行号)

> L10: **Vera** (v-ERR-a) is a programming language designed for large language models to write. The name comes from the L
> L158: The workflow: an LLM agent writes Vera with mandatory contracts; vera check and vera verify check every type and p

## 星数曲线

```mermaid
xychart-beta
    title "aallan/vera 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 425 --> 434
    line [426, 427, 428, 429, 430, 431, 432, 433, 433]
```

2026-12-03 426 → 2027-01-01 433（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e591d4e656fd` · [字段定义](../../DATASET.md)*
