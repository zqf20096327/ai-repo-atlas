# aallan/vera

⭐ 433 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/aallan/vera) · [官网](https://veralang.dev/) · 个人维护

**为 LLM 编写代码设计的可验证编程语言与工具链**

Vera 是一门面向大型语言模型作为主要作者而设计的编程语言：无变量名、使用结构化引用，强制契约（requires/ensures）、显式类型化副作用，经 Z3 求解器静态证明，未决契约转为运行时检查，程序编译为 WebAssembly 在命令行、浏览器或 WASI 主机运行。诊断信息为面向 agent 的修复指令并支持 JSON 输出，通过语言服务器提供编辑器与 agent 集成，以 PyPI 包（veralang）及源码方式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 契约由 Z3 SMT 求解器静态证明，未证明者转为运行时检查或拒绝并给出反例
- 副作用显式写入函数签名（如 <Inference>、<Http>），调用方必须声明完整 effect row
- 编译到 WebAssembly，可在命令行、浏览器与 WASI Preview 2 主机运行
- 错误输出包含原因、修复示例与规范引用，支持 --json 结构化输出

## 适用场景

- 让 LLM agent 在强制契约约束下生成可验证的程序
- 需要 SQL 注入等漏洞在编译期被拒绝的代码生成
- 通过 LSP 为编辑器或 agent 提供语言集成

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: **Vera** (v-ERR-a) is a programming language designed for large language models to write. The name comes from the L
> L27: Vera addresses this by making everything explicit and verifiable. The model doesn't need to be right; it needs to b
> L158: The workflow: an LLM agent writes Vera with mandatory contracts; vera check and vera verify check every type and p

## 星数曲线

```mermaid
xychart-beta
    title "aallan/vera 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 426 --> 434
    line [427, 428, 429, 430, 431, 432, 433, 433]
```

2026-12-04 427 → 2027-01-02 433（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c088c8800a38` · [字段定义](../../DATASET.md)*
