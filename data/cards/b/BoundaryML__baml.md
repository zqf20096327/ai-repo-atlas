# BoundaryML/baml

⭐ 9,736 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BoundaryML/baml) · [官网](https://boundaryml.com/explore) · 组织维护

**面向 agent 开发的编程语言，类型系统减少输出错误**

BAML（Basically A Made-up Language）是一种面向 agent 开发的编程语言，语法类似 TypeScript。其功能设计围绕减少 agent 出错：带 Rust 风格类型系统、运行时类型持久化、类型化错误与静态分析、绿线程与并发、内置测试/eval 框架与 agent 标准库。BAML 函数可被 TS、Python、Go、C#、Java 等语言调用，支持独立运行或增量采用。可通过 brew 安装，并提供 IDE 集成命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型系统在运行时持久化，错误可静态分析
- 内置测试/eval 框架与 agent 标准库
- BAML 函数可从 TS/Python/Go/C#/Java 调用
- 支持独立运行或增量引入现有工程

## 适用场景

- 用类型化语言编写 agent 逻辑并减少输出错误
- 为 agent 项目补充内置测试与 eval 框架
- 在现有 TS/Python 等工程中增量引入 agent 函数

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L9: BAML is the programming language for agents.
> L15: BAML looks like TypeScript, but every feature is built so agents make fewer mistakes:
> L22: - Built-in tests / eval framework
> L25: - Can be run standalone or adopt incrementally (you can call a BAML function from TS, Py, Go, C#, Java, etc).

## 星数曲线

```mermaid
xychart-beta
    title "BoundaryML/baml 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9603 --> 9748
    line [9615, 9618, 9621, 9629, 9653, 9666, 9668, 9671, 9677, 9688, 9693, 9699, 9700, 9701, 9708, 9711, 9714, 9716, 9719, 9722, 9723, 9724, 9731, 9733, 9736, 9736]
```

2026-12-04 9,615 → 2027-01-02 9,736（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6b2474df173a` · [字段定义](../../DATASET.md)*
