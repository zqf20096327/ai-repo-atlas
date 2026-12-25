# assura-lang/assura

⭐ 10 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/assura-lang/assura) · [官网](https://assura-lang.github.io/assura/) · 组织维护

**AI 原生合约式编程语言：写行为合约，AI 实现、SMT 求解器证明**

Assura 是一种 contract-first 编程语言，编译为 Rust：开发者编写行为合约，AI 生成实现，内置的 Z3/CVC5 SMT 求解流程对合约做验证，输出 Verified、Counterexample（含触发输入）、Unknown 或 skipped 四种结果，并按三级检查分层（结构检查 <10ms、可判定 SMT <200ms、重型 SMT <10s）。提供 assura check/build CLI、LSP、VS Code 扩展、MCP server（assura_check/infer/explain 等 6 个工具）供 AI agent 调用，附 heartbleed 等真实 CVE 的合约示例。需要 Rust 1.88+ 工具链；编码不完整片段会显式报告 skipped/Unknown 而非给出证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 合约先行：无实现体时验证 ensures 是否可由 requires 推出，失败时给出精确反例输入
- 三级检查：结构检查、可判定 SMT、重型 SMT 分层执行
- 内置 MCP server，注册 assura_check/assura_infer 等 6 个工具供 AI agent 使用
- 内置 CVE 合约示例（CVE-2014-0160、CVE-2023-4863 等）

## 适用场景

- 为 AI 生成的 Rust 代码提供可机器验证的行为合约
- 在 CI 中用 SMT 验证替代属性测试与模糊测试覆盖边界输入
- 审计现有 crate 的整数溢出等算术缺陷并获取反例
- 通过 MCP 让 AI agent 在修复循环中依据反例迭代代码

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Write what it should do. AI proves it does.**
> L5: A contract-first language for the AI era. You write behavioral contracts.
> L156: The official MCP Registry name is `io.github.assura-lang/assura`. Agent

## 星数曲线

```mermaid
xychart-beta
    title "assura-lang/assura 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b524ef89ad0d` · [字段定义](../../DATASET.md)*
