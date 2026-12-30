# tsotchke/eshkol

⭐ 189 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/tsotchke/eshkol) · [官网](https://eshkol.ai) · 个人维护

**给科研与 ML 开发者的 Scheme 系数学计算语言，AD 为编译原语**

基于 Scheme 的编程语言，将函数式编程与原生自动微分统一：AD 作为语言语义内置（符号/前向/反向模式及任意阶 Taylor 展开），经 LLVM 编译为原生代码，同时支持字节码 VM 与 WebAssembly。内存采用区域分配、无后台 GC。安装提供 macOS/Linux/Windows 安装脚本（含 xla 与可选 cuda 变体），也可 CMake+LLVM 从源码构建；浏览器 Playground 无需安装即可试用。面向科学计算、数值模拟与机器学习开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动微分为语言原语：符号/前向/反向模式与任意阶 Taylor 引擎
- LLVM 生成原生代码，支持 macOS/Linux/Windows 与 WebAssembly
- 区域内存模型无 GC 暂停，零拷贝互操作 C11 与 Fortran 2008
- 浏览器 Playground（73-opcode 字节码 VM 的 WebAssembly REPL）

## 适用场景

- 训练线性/神经网络模型并自动求梯度
- 求解 ODE 等数值模拟任务
- 在浏览器中直接试用 REPL 与 AD 示例
- 编译到 WebAssembly 做浏览器端张量计算

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Eshkol is a Scheme-based programming language that unifies functional programming with native automatic differentiat
> L160: Automatic differentiation is not a library feature—it is intrinsic to the language semantics. Eshkol provides thre

## 星数曲线

```mermaid
xychart-beta
    title "tsotchke/eshkol 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-30"]
    y-axis "stars" 175 --> 191
    line [176, 177, 178, 182, 185, 186, 189, 190, 189]
```

2026-12-01 176 → 2026-12-30 189（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f38e534c7f4a` · [字段定义](../../DATASET.md)*
