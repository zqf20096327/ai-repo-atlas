# contour-terminal/endo

⭐ 34 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/contour-terminal/endo) · [官网](https://contour-terminal.github.io/endo/) · 组织维护

**受 F# 启发的跨平台函数式 shell 编程语言**

Endo 是一个交互式 shell 与脚本语言，将命令行惯例（重定向、glob、&&/||）与函数式编程思想结合：结构化管道以类型化值传递数据、模式匹配与代数类型、类型推断、Result/Option 显式错误处理。原生运行于 Linux、macOS 与 Windows，无需兼容层。项目处于早期开发阶段，语言、内建命令与 API 可能变化；WebAssembly 编译与表格输出等功能尚缺。实验性 AI agent 功能默认关闭，需构建时开启。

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

- 结构化管道：数据以类型化值而非纯文本流动
- F# 风格的模式匹配、Option/Result 类型和类型推断
- 跨平台原生运行（Linux/macOS/Windows）无需兼容层
- 基于类型系统的上下文感知 Tab 补全

## 适用场景

- 用类型化管道做结构化数据处理脚本
- 在多个操作系统间复用同一份 shell 脚本
- 在交互式提示符中执行常规命令行操作

## 场景标签

 · 领域:开发工具/shell

## 证据(README 行号)

> L22: Endo is an interactive shell and scripting language that combines familiar command-line
> L130: The experimental AI agent features are off by default, also in the packages below; build from
> L23: conventions with ideas from functional programming — primarily F#. It runs natively on

## 星数曲线

```mermaid
xychart-beta
    title "contour-terminal/endo 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-27 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8e33cf9c40fd` · [字段定义](../../DATASET.md)*
