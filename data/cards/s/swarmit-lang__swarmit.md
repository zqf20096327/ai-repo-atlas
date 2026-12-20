# swarmit-lang/swarmit

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/swarmit-lang/swarmit) · 组织维护

**面向 AI 生成代码的能力安全静态类型编程语言**

SwarmIt 是一门编译到 WebAssembly 的静态类型编程语言，设计目标是便于人工审查 AI agent 生成的代码。机制包括：默认纯函数、I/O/时钟/随机等副作用须用 uses 声明并在运行时以 --allow 授予；requires/ensures 契约与内联 test 块属于语言本身；编译器输出机器可读的稳定错误码诊断（--json）；生成代码在 wasmi 沙箱中以 fuel 限制执行。需 rustc 1.85+，通过 cargo 从源码安装。当前为 v0.2.0 实验版，语法与 ABI 可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认纯函数，副作用需 uses 声明并经 --allow 运行时授予
- requires/ensures 契约与内联 test 属于语言语法
- 生成 WebAssembly 并在带 fuel 限制的 wasmi 沙箱中执行
- 机器可读诊断：稳定错误码、精确位置、--json 输出

## 适用场景

- 审查 AI agent 生成的代码时确认其能力边界
- 在沙箱中安全运行不可信代码
- 为 LLM 提供 interface/spec 摘要作为上下文

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L5: **A small, statically typed language for code written by AI and reviewed by humans.**
> L33: More and more code is written by AI agents and reviewed by people. SwarmIt is designed to make that review easy and
> L148: SwarmIt is **v0.2.0 and experimental**. Syntax and the ABI may change before 1.0, and every change will be listed 

## 星数曲线

```mermaid
xychart-beta
    title "swarmit-lang/swarmit 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-16 4 → 2026-12-20 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0125a41d21c2` · [字段定义](../../DATASET.md)*
