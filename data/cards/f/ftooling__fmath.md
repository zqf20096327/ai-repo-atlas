# ftooling/fmath

⭐ 10 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ftooling/fmath) · [官网](https://ftooling.dev/fmath/) · 个人维护

**为 fcode 提供精确计算与形式化验证的垂直工具包**

Rust 工作区，含三个 crate：fmath-core 提供离线精确算术、符号归一化、确定性反例搜索、区间界、矩阵与统计、SQLite 证明账本；fmath-mcp 是带 11 个锁定工具的 stdio MCP 服务器；fmath-cli 提供命令行界面。核心机制是区分精确计算、数值证据与形式证明三种状态：Lean 4 采用 fail-closed QED 门（拒绝 sorry/未批准公理/编译期执行构造），Z3 检查带超时与内存上限。Lean 4、Z3、SymPy 均为可选外部组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个 schema 锁定的 MCP 工具，启动时以 SHA-256 校验
- Lean 4 fail-closed QED 门：检测 sorry、公理白名单、拒绝编译期执行构造
- 五种证明状态账本（unverified 到 qed_formal/refuted），带不变量强制
- 可选 Z3 SMT 检查与 SymPy AST 桥接

## 适用场景

- 为数学命题生成并管理形式化证明的状态账本
- 通过 MCP 工具让 agent 调用精确算术与证明验证
- 对有理函数恒等式做等价证明与反例搜索

## 场景标签

 · 领域:开发者工具/形式化验证

## 证据(README 行号)

> L13: - `fmath-mcp`: stdio MCP server with 11 schema-locked tools and strict
> L152: `fmath mcp serve` and the `fmath-mcp` binary serve newline-delimited JSON-RPC over

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fmath 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-26 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c8747c8f7ea6` · [字段定义](../../DATASET.md)*
