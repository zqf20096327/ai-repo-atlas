# tsotchke/eshkol

⭐ 178 · C++ · MIT · 推送 2026-12-09 · [GitHub](https://github.com/tsotchke/eshkol) · [官网](https://eshkol.ai) · 个人维护

**面向科学计算与 AI 的 Scheme 方言编程语言，内建自动微分**

基于 Scheme 的编程语言，将函数式编程与原生自动微分结合，经由 LLVM 编译为本地代码，面向梯度优化、数值模拟与机器学习场景。关键机制：AD 作为编译器原语提供符号/前向/反向三种模式与向量微积分算子；Arena 区域内存管理消除 GC；以 Homotopy Type Theory 为基础的渐近类型系统做编译期检查。要求 CMake、LLVM 与 C17/C++20 编译器从源码构建；另提供浏览器端 WebAssembly REPL Playground。v1.4.0 以 MIT 许可发布，经 1,667 个 CTest 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动微分作为编译器原语：符号/前向/反向模式与任意阶 Taylor 展开
- LLVM 后端本地编译，并支持编译到 WebAssembly（73 操作码字节码 VM）
- Arena 区域内存模型，无 GC 的确定性释放
- 能力策略与 OS 沙箱（Seatbelt/seccomp/Landlock）及类型态资源检查

## 适用场景

- 以 Lisp 语法做梯度优化与神经网络训练实验
- 数值模拟与任意阶导数/泰勒级数的精确符号计算
- 在浏览器 Playground 中试用 REPL 与自动微分
- 构建需要确定性内存行为的实时或生产 ML 程序

## 场景标签

 · 领域:编程语言/科学计算

## 证据(README 行号)

> L5: Eshkol is a Scheme-based programming language that unifies functional programming with native automatic differentiat
> L57: ## Automatic Differentiation
> L88: # Prerequisites: CMake 3.14+, LLVM, C17/C++20 compiler

## 星数曲线

```mermaid
xychart-beta
    title "tsotchke/eshkol 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-23", "2026-12-02", "2026-12-10"]
    y-axis "stars" 173 --> 179
    line [174, 175, 176, 177, 178]
```

2026-11-11 174 → 2026-12-10 178（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2dc7e0b0495d` · [字段定义](../../DATASET.md)*
