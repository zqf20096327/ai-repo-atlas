# hlangdev/h-lang

⭐ 35 · Ruby · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/hlangdev/h-lang) · [官网](https://h-lang.dev) · 个人维护

**x86_64/ARM 混合高低级编程语言，集成 MCP 服务器**

H 是一种针对 x86_64 与 ARM 的编译型编程语言：静态类型与 nil 安全、`def...end` 语法、经 LLVM 或 C 后端原生编译为可执行文件/共享库/静态库，支持 Windows/macOS/Linux/FreeBSD 及 freestanding WebAssembly。内存管理默认 GC，另提供 `@[nogc]`、arena 块与 `--no-gc`。工具链集成 hlc/hlpkg/hl-lsp 等组件，并内置 MCP 服务器（`hlc --mcp`）供诊断、符号与 ABI 检查、构建与测试。项目处于 pre-1.0 阶段，README 声明代码生成过程中使用了 AI 但经人工审计。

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

- 经 LLVM 或 C 后端原生编译，覆盖四大桌面 OS 与 wasm32
- 静态类型、非空类型默认与 nil 安全检查
- 内置 MCP 服务器（stdio）：诊断、符号/ABI 检查、IR 与 C 头文件生成
- C 互操作：直接调用、`--emit-c-header` 及 C++/V 绑定生成器

## 适用场景

- 需要原生编译可执行文件的系统编程项目
- 在 LLM/agent 工作流中通过 MCP 服务器操作语言工具链
- 跨 Linux/Windows/macOS/FreeBSD 的开发与部署
- 与 C/C++ 代码库直接互操作

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L19: `h-lang` is the repository for the **H** programming language (`.hln`).
> L32: - **Built-in MCP server:** `hlc --mcp` (stdio) for diagnostics, symbol and ABI inspection, IR and C-header emission

## 星数曲线

```mermaid
xychart-beta
    title "hlangdev/h-lang 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 36
    line [18, 19, 31, 33, 34, 35, 35]
```

2026-12-19 18 → 2026-12-27 35（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1218825faba6` · [字段定义](../../DATASET.md)*
