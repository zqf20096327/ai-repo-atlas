# buntatoes/h-lang

⭐ 15 · Ruby · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/buntatoes/h-lang) · [官网](https://h-lang.dev) · 个人维护

**面向 x86_64/ARM 的高级与低级混合编程语言**

H 是一种 AOT 编译语言，语法受 Ruby 启发，提供编译期 nil 安全与灵活的内存控制：默认使用自研垃圾回收器，同时支持 @[nogc]、with_arena、--no-gc 与 --freestanding 模式。通过 LLVM 或 C 后端（--backend c）编译为原生二进制、共享库与静态库，覆盖 Linux/Windows/macOS/FreeBSD。工具链包含 hlc 编译器、hlpkg 包管理器、hlfmt 格式化器、hl-lsp 语言服务器、测试运行器及 42 模块标准库，可直接调用 C 并生成 C11 头文件。语法自 0.4.0 起冻结。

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

- 编译期 nil 安全：仅 ? 结尾类型可为 nil，运行前检查
- 内存控制谱系：GC 默认、@[nogc]、arena、--no-gc、--freestanding
- 自带 hlc/hlpkg/hlfmt/hl-lsp 与 42 模块标准库
- C 直接互操作，附 C++ 与 V 绑定生成器

## 适用场景

- 编写需要控制内存布局与 GC 行为的系统程序
- 生成可被 C/C++ 项目调用的原生共享库
- 在 Linux/Windows/macOS/FreeBSD 间构建跨平台二进制

## 场景标签

 · 领域:编程语言/系统编程

## 证据(README 行号)

> L16: H is a compiled language with Ruby-inspired syntax, compile-time `nil` safety, and flexible memory control. It comp
> L19: > Language syntax is frozen as of `0.4.0`. Main updates ship weekly alongside occasional pre-releases. Also, AI was
> L28: - **Batteries included:** Ships with the `hlc` compiler, `hlpkg` package manager, `hlfmt` formatter, `hl-lsp` langu

## 星数曲线

```mermaid
xychart-beta
    title "buntatoes/h-lang 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 3 --> 16
    line [4, 15]
```

2026-12-16 4 → 2026-12-18 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0a2f33533059` · [字段定义](../../DATASET.md)*
