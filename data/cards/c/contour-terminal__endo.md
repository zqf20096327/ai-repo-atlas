# contour-terminal/endo

⭐ 34 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/contour-terminal/endo) · [官网](https://contour-terminal.github.io/endo/) · 组织维护

**跨平台函数式 shell：脚本先经证明再运行**

Endo 是一个交互式 shell 和脚本语言，将命令行惯例与 F# 风格的函数式编程结合：脚本运行前由 Z3 定理证明器进行形式化验证，检测除零、越界、无终止循环等问题；管道传递类型化值而非纯文本，支持模式匹配、代数类型与类型推断。运行于 Linux/macOS/Windows，无需兼容层。当前处于早期开发阶段，语言、内建命令与 API 可能变动；AI agent 功能为实验性，默认关闭。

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

- 脚本运行前经 Z3 定理证明器形式化验证
- 结构化管道以类型化值传递数据
- F# 风格：模式匹配、Option/Result 类型、类型推断
- 跨平台原生运行（Linux/macOS/Windows）

## 适用场景

- 需要脚本在执行前排除除零、越界等运行时错误
- 用类型化管道替代纯文本 shell 管道做数据处理
- 在 Linux/macOS/Windows 间复用同一套脚本

## 场景标签

 · 领域:开发工具/命令行

## 证据(README 行号)

> L5: **A cross-platform shell whose scripts are proven safe before they run.**
> L50: That is formal verification, a proof for every input, done by Endo itself with the theorem prover Z3. A script also
> L153: The experimental AI agent features are off by default, also in the packages below; build from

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `30604453bc17` · [字段定义](../../DATASET.md)*
