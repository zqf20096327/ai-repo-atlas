# hlangdev/h-lang

⭐ 34 · Ruby · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/hlangdev/h-lang) · [官网](https://h-lang.dev) · 个人维护

**面向系统开发的混合高低级静态类型编程语言 H**

H 是一种运行于 x86_64 与 ARM、覆盖 Windows/macOS/Linux/FreeBSD 的编程语言：静态类型与默认非空类型、`def...end` 语法、通过 LLVM 或 C 后端提前编译为可执行文件与静态库；内存管理默认 GC，并提供 `@[nogc]`、arena、`--no-gc`、`--freestanding` 等选项；支持直接调用 C，带 `hlc`、`hlpkg`、`hl-lsp` 等集成工具链，内置 stdio 方式的 MCP 服务器用于诊断、符号/ABI 检查、构建与测试。README 声明项目 pre-1.0，代码生成过程中使用了 AI 并经人工审计，词法器/解析器/类型检查器与 SPEC 为手写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- LLM/C 双后端提前编译，支持四类操作系统
- 默认 GC 之外的 `@[nogc]`、arena、`--no-gc`、`--freestanding` 内存选项
- 内置 MCP 服务器（`hlc mcp`）提供诊断、ABI 检查、构建与测试接口
- 集成工具链含 LSP、格式化、包管理与 C++/V 绑定生成器

## 适用场景

- 编写跨 Windows/Linux/macOS/FreeBSD 的系统级程序
- 在需要无 GC 或裸机（freestanding）场景下开发
- 通过 MCP 让 AI 代理调用编译器诊断与构建能力

## 场景标签

 · 领域:编程语言/系统编程

## 证据(README 行号)

> L19: `h-lang` is the repository for the **H** programming language (`.hln`).
> L32: - **Built-in MCP server:** `hlc mcp` (stdio) for diagnostics, symbol and ABI inspection, IR and C-header emission, 

## 星数曲线

```mermaid
xychart-beta
    title "hlangdev/h-lang 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 17 --> 35
    line [18, 19, 31, 33, 34, 34]
```

2026-12-19 18 → 2026-12-25 34（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a8acc7f8e996` · [字段定义](../../DATASET.md)*
