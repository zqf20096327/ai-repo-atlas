# shd101wyy/Yo

⭐ 46 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/shd101wyy/Yo) · [官网](https://shd101wyy.github.io/Yo/) · 个人维护 · 中文 README

**面向 LLM 编写、人类可读的编译型系统编程语言**

Yo（柚）是一门编译到 C11 的系统编程语言，设计目标是由 LLM 编写代码、由编译器检查、由人类阅读。内置所有权/借用检查、内存安全（原始指针须进 unsafe(...)）、运行时契约断言的形式化验证、显式分配器、显式能力签名（io/allocator/Result）、async/await 与线程并行、C 互操作及 WebAssembly 目标。工具链含包管理、LSP 与面向 agent 的 `yo context`/`yo explain`/`yo fix`。安装脚本可补装 clang 与 git，Apache 2.0（LLVM 例外）许可，目前声明尚在开发中。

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
- requires/ensures 契约在每次构建运行时断言，--report 显示证明状态
- 面向 coding agent 的工具：yo context 输出与已装版本匹配的语言指南
- 无运算符优先级、无函数重载的单一写法设计

## 适用场景

- 让 Claude Code/Cursor 等 agent 安装并编写 Yo 程序
- 编写带运行时契约检查的系统级代码
- 通过 yo.toml 管理依赖并构建到 WebAssembly

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L13: Yo is a compiled systems language designed for LLMs to write safe, correct and
> L35: - Tooling for agents — `yo context` (the language guide for the installed version), coded diagnostics with `yo expl
> L61: Paste this into Claude Code, Codex, Cursor or another coding agent:

## 星数曲线

```mermaid
xychart-beta
    title "shd101wyy/Yo 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 42 --> 47
    line [44, 43, 44, 45, 46, 46]
```

2026-12-04 44 → 2027-01-02 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `333cea0d8f41` · [字段定义](../../DATASET.md)*
