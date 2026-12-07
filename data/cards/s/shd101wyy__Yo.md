# shd101wyy/Yo

⭐ 44 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/shd101wyy/Yo) · [官网](https://shd101wyy.github.io/Yo/) · 个人维护 · 中文 README

**为 LLM 编写、人类可读而设计的编译型系统编程语言**

Yo（柚）是一门编译到 C11 的系统编程语言，定位为 LLM 负责写、编译器负责检查、人类负责阅读。语言内置所有权/借用检查、显式分配器、基于 Z3 的编译期形式化验证（requires/ensures 契约与细化类型）、编译期求值、async/await 与线程并行、C 互操作，并提供 yo init/build/fmt/lsp 等工具链与包管理。为 agent 提供专门工具：yo context 输出与安装版本一致的语言指南、yo explain/fix 提供编码诊断。当前标注为 WIP 未就绪。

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

- 所有权/借用检查、显式分配器等内存安全机制，unsafe 需 pragma 显式放开
- 基于 Z3 的编译期形式化验证，失败时给出反例
- 面向 agent 的工具链：yo context 语言指南、yo explain/yo fix 诊断
- 单命令安装脚本，自动补装 clang 与 git，支持 --from-source

## 适用场景

- 让 Claude Code/Cursor 等 coding agent 安装并编写 Yo 程序
- 需要编译期形式化验证的系统编程项目
- 为 LLM 工作流维护版本一致的语言文档（yo context）

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L13: Yo is a compiled systems language designed for LLMs to write safe, correct and
> L34: - Tooling for agents — `yo context` (the language guide for the installed version), coded diagnostics with `yo expl

## 星数曲线

```mermaid
xychart-beta
    title "shd101wyy/Yo 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-18", "2026-11-19", "2026-12-07"]
    y-axis "stars" 38 --> 45
    line [39, 41, 42, 44, 44]
```

2026-11-07 39 → 2026-12-07 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4c31b527ab7d` · [字段定义](../../DATASET.md)*
