# aallan/vera

⭐ 433 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aallan/vera) · [官网](https://veralang.dev/) · 个人维护

**为 LLM 编写而设计的可验证编程语言及工具链**

Vera 是一门面向大语言模型作为代码作者的编程语言：无变量名（用 @Int.0 等结构化引用）、强制契约（requires/ensures 由 SMT 求解器静态证明）、类型化效应行（LLM 推理、HTTP 需在签名中显式声明）、错误信息为模型提供修复指令并支持 JSON 输出。程序编译为 WebAssembly，可在命令行、浏览器或 WASI 主机运行。通过 PyPI 的 veralang 包或 GitHub 源码安装，提供语言服务器（[lsp]）用于编辑器与 agent 集成。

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

- 强制契约 + Z3 求解器静态证明，不可证明的契约转为运行时检查
- 效应类型化：调用 LLM 或 HTTP 必须在签名声明，调用方需显式允许
- SQL 查询字符串不可拼接构造，注入形态无法通过编译
- 错误诊断含修复示例与 spec 引用，支持 --json 结构化输出

## 适用场景

- 让 LLM agent 生成带可验证契约的代码并用 vera verify 校验
- 将 agent 写的程序编译为 WebAssembly 在浏览器或 WASI 主机运行
- 通过语言服务器为编辑器或 agent 提供语言集成

## 场景标签

`代码生成` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `6637fc53785d` · [字段定义](../../DATASET.md)*
