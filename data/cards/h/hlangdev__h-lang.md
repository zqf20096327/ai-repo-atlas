# hlangdev/h-lang

⭐ 31 · Ruby · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/hlangdev/h-lang) · [官网](https://h-lang.dev) · 个人维护

**为系统程序员提供可控制内存模型的高阶/低阶混合语言**

H 是静态类型编程语言，经 LLVM 或 C 后端（--backend c）提前编译为 x86_64 与 ARM 原生代码，支持 Linux、Windows、macOS、FreeBSD。语法采用 Ruby 风格块，编译期强制 nil 检查；默认使用以 H 编写的垃圾回收器，并提供 @[nogc]、with_arena、--no-gc、--freestanding 等手动/零 GC 模式。工具链含 hlc 编译器、hlpkg 包管理器、hl-lsp 语言服务器、格式化器、静态检查器等，可直接调用 C 并生成 C11 头文件。README 声明语言特性与语法已冻结，当前工作集中于修复 bug。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提前编译为原生代码，支持 LLVM 与 C 双后端
- 默认 GC 之外提供 @[nogc]/arena/--no-gc/--freestanding 内存控制模式
- 完整工具链：编译器、包管理器、LSP、格式化器、静态检查器
- 可直接调用 C，并生成 C11 头文件与 C++/V 绑定

## 适用场景

- 编写需要手动控制内存分配的系统级程序
- 开发需输出静态库或共享库的原生项目
- 在 Windows/macOS/Linux/FreeBSD 四平台交叉产出可执行文件

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L12: The **H** programming language (h-lang.dev). `h-lang` is the name of this repository.
> L14: H is a statically typed language that compiles ahead of time to native code through LLVM or C (`--backend c`). It u
> L37: - **Toolchain:** Includes the `hlc` compiler, `hlpkg` package manager, `hlfmt` formatter, `hl-lsp` language server,

## 星数曲线

```mermaid
xychart-beta
    title "hlangdev/h-lang 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 17 --> 32
    line [18, 19, 31]
```

2026-12-19 18 → 2026-12-22 31（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a6a91cf2ff2e` · [字段定义](../../DATASET.md)*
