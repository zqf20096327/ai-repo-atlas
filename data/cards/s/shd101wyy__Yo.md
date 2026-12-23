# shd101wyy/Yo

⭐ 45 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/shd101wyy/Yo) · [官网](https://shd101wyy.github.io/Yo/) · 个人维护 · 中文 README

**为 LLM 编写、人类阅读设计的系统级编程语言**

编译型系统语言，编译到 C11 并交给 C 编译器完成后续工作，编译器由 Yo 自举。语言机制包括所有权与借用检查、默认内存安全（unsafe 需显式 pragma 并可生成报告）、显式分配器、基于 Z3 的 requires/ensures 契约与精化类型编译期形式化验证、显式能力标注、async/await 与线程并行、C 互操作。工具链含 yo init/build/test/fmt、LSP、面向 agent 的 yo context/yo explain/yo fix。提供 macOS/Linux/Windows 安装脚本，支持源码构建与 WebAssembly 目标。作者称尚在开发中、未就绪。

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

- requires/ensures 契约与精化类型由 Z3 在编译期证明，失败给出反例
- 所有权/借用检查参照 Rust 模型，类型携带来源信息
- 面向 agent 的工具链：yo context 输出与安装版本匹配的语言指南，yo explain/fix 提供编码诊断
- yo.toml 包管理与构建系统，支持 WebAssembly 目标

## 适用场景

- 让 coding agent 安装 Yo 并按 yo context 编写与验证系统程序
- 需要编译期形式化验证的 C11 层面系统开发
- Rust/C++ 使用者学习一门带所有权模型的新语言

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Yo is a compiled systems language designed for LLMs to write safe, correct and
> L35: - Tooling for agents — `yo context` (the language guide for the installed version), coded diagnostics with `yo expl
> L61: Paste this into Claude Code, Codex, Cursor or another coding agent:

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `aa3aff4c63ff` · [字段定义](../../DATASET.md)*
