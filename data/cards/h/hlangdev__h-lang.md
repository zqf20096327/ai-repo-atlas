# hlangdev/h-lang

⭐ 34 · Ruby · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/hlangdev/h-lang) · [官网](https://h-lang.dev) · 个人维护

**面向 x86_64 与 ARM 的高/低级混合编程语言及工具链**

H 是一种静态类型、可原生编译（AOT）的编程语言，通过 LLVM 或 C 后端生成可执行文件与静态库，支持 GC 与 nogc/arena/no-gc 等多种内存策略，提供 C 互操作（直接调用、头文件生成、C++/V 绑定生成器）和集成工具链（编译器 hlc、包管理 hlpkg、格式化、LSP、测试等）。目标用户是系统与应用开发者，覆盖 Windows/macOS/Linux/FreeBSD。语言特性与语法已冻结，后续仅做缺陷修复；README 声明开发过程使用了 AI 生成文档/代码且经人工审计。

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

- 经 LLVM 或 C 后端（--backend c）AOT 编译为原生可执行文件、共享库与静态库
- 默认纯 H 实现的 GC，另提供 @[nogc]、with_arena、--no-gc、--freestanding
- C 互操作：直接调用、--emit-c-header、hl-bindgen-cpp/hl-bindgen-v 绑定生成器
- 集成工具链含 hlc、hlpkg、hl-lsp 及 hlc mcp

## 适用场景

- 编写同时需要高级抽象与底层控制的跨平台程序
- 通过 C 互操作集成既有 C/C++ 代码库
- 构建无 GC 或自由运行环境（freestanding）的系统级程序

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L42: > The **H** language features, syntax, and grammar are frozen. No major features will be added, ongoing work focuse
> L28: - **Integrated toolchain:** `hlc`, `hlpkg`, `hlfmt`, `hl-lsp`, `hlproj`, `hlcheck`, `hlrun`, `hlc test`, `std/`, an

## 星数曲线

```mermaid
xychart-beta
    title "hlangdev/h-lang 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 17 --> 35
    line [18, 19, 31, 33, 34]
```

2026-12-19 18 → 2026-12-24 34（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ecb2132bf4a0` · [字段定义](../../DATASET.md)*
