# shd101wyy/Yo

⭐ 45 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/shd101wyy/Yo) · [官网](https://shd101wyy.github.io/Yo/) · 个人维护 · 中文 README

**为 LLM 编写、人类可读的编译型系统编程语言**

一门编译到 C11 的系统编程语言：由 LLM 编写代码、编译器做检查、人类阅读。内置所有权/借用检查（类似 Rust 的编译期检查）、显式分配器、requires/ensures 运行时契约、编译期求值、async/await、C 互操作、WebAssembly 目标。为 agent 提供专用工具链：yo context 输出与已装版本一致的语言指南，yo explain/fix 提供诊断；配套 yo init/build/test 构建系统、LSP 与 VS Code 扩展。当前标记为 Work in Progress。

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

- 编译到 C11，编译器由 Yo 自举
- 所有权/借用检查、unsafe 需显式 pragma 且可生成 unsafe-report
- 面向 agent 的工具：yo context、yo explain、yo fix
- requires/ensures 契约在每次构建中运行时断言

## 适用场景

- 让编码 agent（如 Claude Code/Cursor）用 Yo 编写内存安全的系统程序
- 需要形式化契约与显式能力标注的系统开发
- 通过 yo context 让 agent 获取与已装版本一致的语言指南

## 场景标签

 · 领域:编程语言/系统编程

## 证据(README 行号)

> L11: **Written by models. Checked by the compiler. Read by people.**
> L13: Yo is a compiled systems language designed for LLMs to write safe, correct and
> L14: fast programs, and for people to read them. It compiles to C11 and lets your C
> L35: - Tooling for agents — `yo context` (the language guide for the installed version), coded diagnostics with `yo expl

## 星数曲线

```mermaid
xychart-beta
    title "shd101wyy/Yo 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 42 --> 46
    line [44, 43, 44, 45, 45]
```

2026-11-24 44 → 2026-12-23 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `24d3b97e9c28` · [字段定义](../../DATASET.md)*
