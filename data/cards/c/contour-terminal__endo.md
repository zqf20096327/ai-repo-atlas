# contour-terminal/endo

⭐ 34 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/contour-terminal/endo) · [官网](https://contour-terminal.github.io/endo/) · 组织维护

**跨平台、受 F# 函数式启发的 shell 与脚本语言**

Endo 是一个交互式 shell 和脚本语言，将命令行惯例与函数式编程（主要来自 F#）结合。核心机制包括：管道传递类型化记录而非纯文本、模式匹配与代数类型（Option/Result/判别联合）、类型推断、默认不可变绑定。同时兼容 Bash 的常见用法（重定向、glob、&&/||）。支持 Linux/macOS/Windows，同一源码原生运行。项目处于早期开发阶段，语言与内建 API 可能变动。安装方式为源码构建或 Ubuntu LTS 的 .deb 包。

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

- 结构化管道：数据以类型化记录在管道各阶段间传递，无需文本解析
- F# 风格语言：模式匹配、类型推断、不可变绑定、一等函数
- Bash 兼容：重定向、glob、&&/|| 与命令执行照常工作
- 类型系统驱动的上下文感知 Tab 补全

## 适用场景

- 替代日常 shell，用结构化管道处理命令输出
- 编写可跨 Linux/macOS/Windows 运行的脚本
- 以函数式风格做数据过滤、映射与模式匹配

## 场景标签

 · 领域:开发工具/命令行

## 证据(README 行号)

> L19: Endo is an interactive shell and scripting language that combines familiar command-line
> L143: The experimental AI agent features are off by default, also in the packages below; build from
> L146: ### Debian / Ubuntu (`.deb`)

## 星数曲线

```mermaid
xychart-beta
    title "contour-terminal/endo 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-25 34 → 2026-12-24 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f7c26111fe35` · [字段定义](../../DATASET.md)*
