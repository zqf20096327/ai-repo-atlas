# BoundaryML/baml

⭐ 9,688 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/BoundaryML/baml) · [官网](https://boundaryml.com/explore) · 组织维护

**面向 agent 开发的领域编程语言，减少模型输出错误**

BAML（Basically A Made-up Language）是一种用于编写 agent 的编程语言，语法外观类似 TypeScript。语言特性围绕降低 agent 出错设计：静态类型系统、类型在运行时保留、错误可静态分析、内置测试/评测框架与 agent 标准库，支持绿色线程与并发。BAML 函数可从 TypeScript、Python、Go、C#、Java 等语言调用，支持独立运行或增量采用。macOS 下通过 brew 安装，并提供 IDE 插件与初始化命令。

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

- 静态类型系统，运行时保留类型信息，错误可静态分析
- 内置测试/评测框架与 agent 标准库
- BAML 函数可被 TS/Py/Go/C#/Java 等语言调用
- 提供 brew 安装、CLI 与 IDE 插件

## 适用场景

- 用类型化的领域语言编写 agent 逻辑
- 为 agent 构建内置测试与评测流程
- 在现有 TS/Python/Go 等项目中增量引入 agent 函数

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: BAML is the programming language for agents.
> L22: - Built-in tests / eval framework
> L25: - Can be run standalone or adopt incrementally (you can call a BAML function from TS, Py, Go, C#, Java, etc).

## 星数曲线

```mermaid
xychart-beta
    title "BoundaryML/baml 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 9498 --> 9705
    line [9515, 9516, 9519, 9525, 9527, 9530, 9532, 9533, 9582, 9593, 9601, 9604, 9608, 9611, 9615, 9618, 9621, 9629, 9653, 9666, 9668, 9671, 9677, 9688]
```

2026-11-17 9,515 → 2026-12-16 9,688（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e5b7bc5e3e40` · [字段定义](../../DATASET.md)*
