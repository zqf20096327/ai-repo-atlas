# hlangdev/h-lang

⭐ 35 · Ruby · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/hlangdev/h-lang) · [官网](https://h-lang.dev) · 个人维护

**面向系统开发者的混合高级/低级编程语言 H**

H 是一种可在高级与低级风格间伸缩的编程语言（.hln），通过 LLVM 或 C 后端预编译为 Linux/Windows/macOS/FreeBSD 的可执行文件。提供静态类型与 nil 安全、默认 GC 加上 nogc/arena/freestanding 等内存选项、C/C++/V 互操作绑定生成器，以及 hlc/hlpkg/hl-lsp 等一体化工具链。内置 MCP 服务器（hlc mcp）供 agent 调用诊断、符号/ABI 检查、构建与测试。当前 pre-1.0，安装脚本与源码构建路径均已提供。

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

- LLVM 或 C 后端原生编译，支持四大平台
- 静态类型、非空类型默认与编译期 nil 检查
- 内置 MCP 服务器（hlc mcp）暴露诊断、构建、测试能力
- 纯 H 实现的 GC，另含 @[nogc]、arena、--freestanding 等选项

## 适用场景

- 编写可编译为原生可执行文件的系统级程序
- 通过 MCP 让 AI agent 调用编译器做诊断与构建
- 通过 C/C++ 绑定生成器复用既有本地库

## 场景标签

 · 领域:系统编程/开发工具

## 证据(README 行号)

> L22: > **H** is pre-1.0. It is in a relatively stable spot and used in my own projects, and its syntax, grammar, and fea
> L32: - **Built-in MCP server:** `hlc mcp` (stdio) for diagnostics, symbol and ABI inspection, IR and C-header emission, 

## 星数曲线

```mermaid
xychart-beta
    title "hlangdev/h-lang 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 17 --> 36
    line [18, 19, 31, 33, 34, 35]
```

2026-12-19 18 → 2026-12-26 35（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2b461ca7f84f` · [字段定义](../../DATASET.md)*
