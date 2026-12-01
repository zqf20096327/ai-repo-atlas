# shd101wyy/Yo

⭐ 44 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/shd101wyy/Yo) · [官网](https://shd101wyy.github.io/Yo/) · 个人维护 · 中文 README

**为 LLM 编写、人类可读而设计的编译型系统编程语言**

一门编译到 C11 的系统编程语言，设计目标是让 LLM 编写安全、正确、高效的程序并由人阅读。编译器本身用 Yo 写成并可自举。语言特性包括所有权/借用检查、默认内存安全（不安全操作需 pragma 声明）、显式分配器、基于 Z3 的编译期形式化验证（requires/ensures 契约与细化类型）、编译期求值、能力显式化与 async/await、C 互操作、构建系统与 WebAssembly 目标。为 agent 提供专门工具链：yo context 语言指南、yo explain/fix 编码诊断、LSP 与 VS Code 扩展。当前处于 WIP 未就绪状态，脚本安装器会补装 clang 和 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 形式化验证：requires/ensures 契约与细化类型由 Z3 在编译期证明，失败给出反例
- 所有权/借用模型类似 Rust 的编译期借用检查，Rc/Arc 显式共享
- 面向 agent 的工具链：yo context、yo explain、yo fix、yo lsp
- 无运算符优先级、无函数重载的单一写法设计

## 适用场景

- 让 Claude Code/Codex 等编码 agent 安装并学习 Yo 后直接开发项目
- 需要编译期形式化验证保证正确性的系统程序
- LLM 生成、人工审读的协作式代码编写流程

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L11: **Written by models. Checked by the compiler. Read by people.**
> L13: Yo is a compiled systems language designed for LLMs to write safe, correct and
> L34: - Tooling for agents — `yo context` (the language guide for the installed version), coded diagnostics with `yo expl

## 星数曲线

```mermaid
xychart-beta
    title "shd101wyy/Yo 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-19", "2026-12-01"]
    y-axis "stars" 38 --> 45
    line [39, 40, 41, 39, 41, 42, 44, 44]
```

2026-10-29 39 → 2026-12-01 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `454af8299089` · [字段定义](../../DATASET.md)*
