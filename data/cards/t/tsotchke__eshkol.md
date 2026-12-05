# tsotchke/eshkol

⭐ 177 · C++ · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tsotchke/eshkol) · [官网](https://eshkol.ai) · 个人维护

**Scheme 系科学计算与 AI 语言：自动微分为编译器原语**

基于 Scheme 的编程语言，将函数式编程与原生自动微分统一：AD 作为编译器原语提供符号、前向、反向三种模式及向量微积分算子，支持任意阶 Taylor 展开；经 LLVM 编译为原生代码，也可编译到 WebAssembly 在浏览器运行。内存管理采用基于 arena 的区域机制、无独立垃圾回收器；类型系统建立在 Homotopy Type Theory 之上。用 C17/C++20 编写，构建需 CMake 3.14+、LLVM 与 C++20 编译器。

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

- 自动微分作为语言原语：符号/前向/反向三种模式与向量微积分算子
- LLVM 原生编译，跨 macOS/Linux/Windows，并可编译为 WebAssembly
- arena 区域内存管理，无垃圾回收器，声明确定性释放
- 提供 22 个原语的 consciousness engine（逻辑编程、主动推理、全局工作空间）

## 适用场景

- 以可微编程方式训练线性/神经网络模型并求解 ODE
- 需要精确符号微分与任意阶导数的数学计算
- 在浏览器中通过 WASM Playground 运行 REPL 与示例程序

## 场景标签

 · 领域:编程语言/科学计算

## 证据(README 行号)

> L5: Eshkol is a Scheme-based programming language that unifies functional programming with native automatic differentiat
> L117: Automatic differentiation is not a library feature—it is intrinsic to the language semantics. Eshkol provides thre

## 星数曲线

```mermaid
xychart-beta
    title "tsotchke/eshkol 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-12", "2026-11-23", "2026-12-02", "2026-12-05"]
    y-axis "stars" 173 --> 178
    line [176, 174, 175, 176, 177, 177]
```

2026-11-02 176 → 2026-12-05 177（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f8a075e8fc08` · [字段定义](../../DATASET.md)*
