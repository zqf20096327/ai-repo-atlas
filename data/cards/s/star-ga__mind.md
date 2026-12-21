# star-ga/mind

⭐ 10 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/star-ga/mind) · [官网](https://mindlang.dev) · 个人维护

**面向智能系统的确定性张量编程语言与编译器工具链**

MIND 是一种编程语言加编译器工具链：提供声明式张量代数、静态形状推断与自动微分，通过确定性整数与 Q16.16 定点数 lowering 生成跨 x86/ARM 位级一致的产物。编译器自带 fmt/check/lint 子命令与 GitHub Actions 工作流；默认原生后端仅支持 x86-64 Linux，其余平台需切换 MLIR 后端。当前工具链仍含 Rust 与 MLIR/LLVM 组件，原生自举按路线图逐步推进。开源部分含参考 CPU 解释器，生产级 CPU/GPU/加速器后端在闭源 mind-runtime 中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性编译：整数与 Q16.16 定点 lowering 跨 CPU 基底位级一致
- 声明式张量代数、静态形状推断与自动微分（Core v1 算子）
- mindc 内置 fmt/check/lint 与可复用 GitHub Actions 工作流
- 纯 MIND NATIVE-ELF 后端实现三阶段自举固定点

## 适用场景

- 编写需要跨硬件位级一致输出的张量程序
- 构建带自动微分的智能系统原型与实验
- 在 CI 中对 .mind 源码做格式化与 lint 门禁
- 研究编译器自举与定点数 lowering 技术

## 场景标签

 · 领域:编程语言/编译器基础设施

## 证据(README 行号)

> L21: **MIND** is a deterministic compiler: its deterministic-integer and Q16.16 fixed-point lowering produces output tha
> L23: MIND combines declarative tensor algebra, static shape inference, and automatic differentiation for building intell
> L57: This repository contains the open-core stack: the MIND language, type system, compiler front-end, IR, and MLIR lowe

## 星数曲线

```mermaid
xychart-beta
    title "star-ga/mind 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d1773c1cef85` · [字段定义](../../DATASET.md)*
