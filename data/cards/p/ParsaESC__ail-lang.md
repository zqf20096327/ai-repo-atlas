# ParsaESC/ail-lang

⭐ 3 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/ParsaESC/ail-lang) · [官网](https://agentlanguages.dev) · 个人维护

**面向 AI Agent 编程场景的编译型系统语言**

AIL 是一门编译到严格 ISO C11 的系统编程语言，工具链为零外部依赖的 Rust 编译器 ailc-rs（约 2.5 MB），内置包管理、stdio MCP 服务器与 LSP 3.17 服务器，以及 test/fmt/lint/fix/repl 等子命令。设计目标面向 AI Agent 工作流：中位数 5 ms 检查延迟、25-token 紧凑 JSON 诊断、@pre/@post 契约与 @prop 属性测试、受检效应注解（@fs/@net 等）。v2 已移除 Python 编译器并退役 LLVM/CUDA/ROCm/WASM 后端，局限性记录在 GAPS.md；尚无中央包注册表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25-token 紧凑 JSON 诊断与 5 ms 中位检查延迟（Agent benchmark v2）
- 内置 stdio MCP 服务器（ailc-rs mcp）供 Claude Desktop、Cursor、Gemini CLI 等客户端接入
- 内置 @pre/@post 契约、@prop 属性测试与传递性强制检查的效应注解
- 编译输出为严格 ISO C11，带 RAII 所有权与 NLL 借用检查

## 适用场景

- 让 AI 编码 Agent 通过 MCP 服务器以低 token 诊断进行多轮代码修复
- 生成内存安全的原生 C11 二进制
- 编写需要静态检查副作用（文件/网络/进程）的系统代码

## 场景标签

 · 领域:开发工具/编程语言

## 证据(README 行号)

> L17: - **Single zero-dependency native compiler (`ailc-rs`)**: ~2.5 MB stripped binary built directly with `rustc` (zero
> L52: # Start stdio MCP server for AI coding agents (Claude Desktop, Cursor, Gemini CLI, etc.)
> L84: - **Pretraining familiarity**: LLMs already know Python, Rust, and C11 with 0 spec tokens. AIL requires injecting A

## 星数曲线

```mermaid
xychart-beta
    title "ParsaESC/ail-lang 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `fff673be843e` · [字段定义](../../DATASET.md)*
