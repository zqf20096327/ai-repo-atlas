# aallan/vera

⭐ 431 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/aallan/vera) · [官网](https://veralang.dev/) · 个人维护

**为 LLM 编写而设计的可验证编程语言**

Vera 是一种面向大语言模型作为代码作者的编程语言：无变量名、以结构化引用（@Int.0）命名，契约（requires/ensures）为强制项，副作用以类型化 effect 显式声明，程序编译为 WebAssembly，可在命令行、浏览器或 WASI Preview 2 主机运行。`vera verify` 用 Z3 SMT 求解器静态证明契约，无法证明的转为运行时检查，错误诊断以面向模型的修复指令形式输出（含稳定错误码与 JSON）。通过 PyPI 安装 `veralang`，Python 3.11+。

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

- 强制契约 + SMT 静态证明，未证明项降级为运行时检查
- 无变量名设计，以结构化引用消除命名相关错误
- 类型化 effect 行（Inference/Http 等需显式声明）
- 错误诊断面向 agent：含原因、修复示例与规范引用

## 适用场景

- 让 LLM agent 编写带机器可验证契约的程序
- 从语言层面杜绝 SQL 注入等可静态判定的缺陷
- 将验证过的逻辑编译为 WebAssembly 多端运行

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: **Vera** (v-ERR-a) is a programming language designed for large language models to write. The name comes from the L
> L158: The workflow: an LLM agent writes Vera with mandatory contracts; vera check and vera verify check every type and p

## 星数曲线

```mermaid
xychart-beta
    title "aallan/vera 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 423 --> 432
    line [424, 425, 426, 427, 428, 429, 430, 431, 431]
```

2026-11-27 424 → 2026-12-26 431（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d46c7106f0d0` · [字段定义](../../DATASET.md)*
