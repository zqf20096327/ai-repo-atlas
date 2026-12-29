# shd101wyy/Yo

⭐ 46 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/shd101wyy/Yo) · [官网](https://shd101wyy.github.io/Yo/) · 个人维护 · 中文 README

**为 LLM 编写、人类可读的编译型系统语言（WIP）**

编译型系统语言，编译到 C11 后由现有 C 编译器完成编译，编译器自身用 Yo 编写并自举。语言机制包括所有权/借用（编译期检查）、raw 指针与内联汇编须置于 unsafe(...)、requires/ensures 契约在运行时断言、显式分配器与能力签名、async/await 与线程并行、C 互操作、yo.toml 构建与 WebAssembly 目标。工具链面向编码代理：yo context 输出与安装版本匹配的语言指南，yo explain/fix 提供诊断，yo init 生成 AGENTS.md/CLAUDE.md，因语言不在训练数据中需代理先读取指南。状态为 Work in Progress，未就绪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译到 C11，支持 WebAssembly 目标，编译器自举
- 所有权/借用编译期检查与 unsafe(...) 显式标注
- requires/ensures 契约断言与 --report 证明报告
- 代理工具链：yo context / yo explain / yo fix，生成 AGENTS.md 与 CLAUDE.md

## 适用场景

- 让 Claude Code/Codex/Cursor 等编码代理安装并编写 Yo 程序
- 需要编译期内存安全检查的系统编程
- 需要 requires/ensures 运行时契约断言的项目开发

## 场景标签

 · 领域:编程语言/系统编程

## 证据(README 行号)

> L11: **Written by models. Checked by the compiler. Read by people.**
> L13: Yo is a compiled systems language designed for LLMs to write safe, correct and
> L35: - Tooling for agents — `yo context` (the language guide for the installed version), coded diagnostics with `yo expl

## 星数曲线

```mermaid
xychart-beta
    title "shd101wyy/Yo 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-29"]
    y-axis "stars" 42 --> 47
    line [44, 43, 44, 45, 46, 46]
```

2026-11-30 44 → 2026-12-29 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `08e3963580c6` · [字段定义](../../DATASET.md)*
