# sfw/forma

⭐ 23 · Rust · MIT · 推送 2026-07-28 · [GitHub](https://github.com/sfw/forma) · [官网](https://www.forma-lang.dev) · 个人维护

**面向 AI 编码时代的系统编程语言原型，为代理生成代码提供可验证性**

Forma 是一个仍在研究原型阶段的编程语言与编译器，围绕'代理生成代码快于人工审读'的场景设计：提供仿射所有权、能力门控的副作用、契约与机器可读的编译器工具链，验证报告区分测试、穷尽检查与形式化证明等不同置信状态。以 Rust 构建并从源码运行，含解释器、LLVM 后端（实验性）、包管理与 LSP/VS Code 元数据。官方声明 0.x 不承诺源码兼容，注册表与 Git 依赖被有意拒绝，形式化验证仅覆盖有限的纯函数子集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 仿射所有权与借用检查，非 Copy 值显式 move/clone
- 运行时能力门控（--allow-read/write/network/exec/env）限定程序权限
- 三级验证：生成测试、有界穷尽检查、对接 Z3 的形式化证明
- 输出 grammar/builtins 等机器可读工件供代理与编辑器使用

## 适用场景

- 需要审读代理生成代码时获取区分测试与证明的验证报告
- 以最小权限能力标志运行不可信生成代码
- 为代理提供紧凑的语言参考与机器可读语法工件

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **A programming-language prototype for code you need to trust—especially when an agent writes it.**
> L7: Forma asks a concrete question: if software agents generate and revise code faster
> L11: Version 0.2 explores one answer: a small language with affine ownership,

## 星数曲线

```mermaid
xychart-beta
    title "sfw/forma 星数(近 12 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 24
    line [12, 13, 14, 15, 16, 17, 18, 19, 21, 22, 23, 23]
```

2026-12-12 12 → 2027-01-02 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `6fcfcc06d229` · [字段定义](../../DATASET.md)*
