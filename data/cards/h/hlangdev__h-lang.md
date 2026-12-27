# hlangdev/h-lang

⭐ 35 · Ruby · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/hlangdev/h-lang) · [官网](https://h-lang.dev) · 个人维护

**面向系统程序员的混合高低级编程语言 H**

H 是面向 x86_64、ARM 与 freestanding WebAssembly 的静态类型编程语言，提供 nil 安全、AOT 编译（LLVM 或 C 后端）、GC 与 nogc/arena/no-gc 等多种内存策略、C/C++/V 互操作，并集成 hlc、hlpkg、hl-lsp 等工具链。内置 MCP 服务器（hlc --mcp）供 AI 工具做诊断、符号检查与构建测试。提供各平台安装脚本、PPA、Homebrew、FreeBSD Ports 与源码构建；项目处于 pre-1.0，语法已冻结。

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

- 通过 LLVM 或 C 后端 AOT 编译为可执行文件，支持 Linux/Windows/macOS/FreeBSD 与 wasm32
- 非空类型默认、编译期 nil 检查，GC 之外提供 nogc/arena/--no-gc 选项
- 内置 MCP 服务器（hlc --mcp）提供诊断、符号/ABI 检查、IR 与 C 头文件生成、构建与测试
- 工具链含 hlc、hlpkg、hlfmt、hl-lsp 等，并支持 11 种编辑器插件

## 适用场景

- 编写跨 Windows/macOS/Linux/FreeBSD 的系统级程序
- 通过 MCP 让 AI 编码工具检查与构建 H 项目
- 需要 GC 与手动内存管理切换的场景

## 场景标签

 · 领域:编程语言/开发工具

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2dd8e25708dd` · [字段定义](../../DATASET.md)*
