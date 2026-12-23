# hlangdev/h-lang

⭐ 33 · Ruby · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/hlangdev/h-lang) · [官网](https://h-lang.dev) · 个人维护

**面向系统与通用编程的混合层级语言 H，带集成工具链**

H（.hln）编程语言的官方仓库，提供可读语法的静态类型语言与集成工具链（hlc、hlpkg、hl-lsp 等）。语言默认非空类型并编译期校验，通过 LLVM 或 C 后端 AOT 编译为可执行文件、共享库和静态库，覆盖 Linux、Windows、macOS、FreeBSD。内存管理提供纯 H 实现的 GC，另可选用 @[nogc]、arena、--no-gc 与 --freestanding。支持直接调用 C 及生成 C++/V 绑定。语言特性已冻结，后续仅修复缺陷与改进现有功能。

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

- 静态类型与编译期 nil 安全检查（默认非空）
- 通过 LLVM 或 C 后端（--backend c）原生 AOT 编译
- 灵活内存选项：GC、@[nogc]、with_arena、--no-gc、--freestanding
- 集成工具链含 hlc、hlpkg、hl-lsp、hlc mcp 等组件

## 适用场景

- 在 Linux/Windows/macOS/FreeBSD 上编译原生可执行程序
- 需要 GC 之外内存控制方式（nogc/arena/freestanding）的系统编程
- 通过 C 互操作与绑定生成器接入 C/C++ 代码

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L19: `h-lang` is the repository for the **H** programming language (`.hln`).
> L25: - **Native compilation:** Compiles ahead of time via LLVM or C (`--backend c`) to executables, `--shared`, and `--s
> L42: > The **H** language features, syntax, and grammar are frozen. No major features will be added, ongoing work focuse

## 星数曲线

```mermaid
xychart-beta
    title "hlangdev/h-lang 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17 --> 34
    line [18, 19, 31, 33]
```

2026-12-19 18 → 2026-12-23 33（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `662394efe49e` · [字段定义](../../DATASET.md)*
