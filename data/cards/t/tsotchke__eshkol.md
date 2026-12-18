# tsotchke/eshkol

⭐ 185 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/tsotchke/eshkol) · [官网](https://eshkol.ai) · 个人维护

**给科学计算与 AI 开发者的原生自动微分 Lisp 语言**

基于 Scheme 的编程语言，将自动微分作为编译器原语，提供精确的符号、前向与反向模式微分及向量微积分算子；编译到 LLVM 原生代码，也提供 73 操作码字节码 VM 与 WebAssembly 浏览器运行路径。内存管理采用区域回收，无独立垃圾回收调度；类型系统以 Homotopy Type Theory 为基础，支持编译期检查。源码构建需 CMake 3.14+、LLVM 与 C17/C++20 编译器，也可通过网站 Playground 免安装试用。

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

- 自动微分作为编译器原语：前向、反向、符号三种模式及任意阶 Taylor 展开
- LLVM 原生编译与 WebAssembly/WebGPU 后端，内置 PNG/JPEG 等零依赖编解码器
- 无垃圾回收的区域内存管理与所有权/类型注解静态检查
- 提供能力策略、seccomp/Landlock 沙箱与资源 typestate 编译期检查

## 适用场景

- 用 Lisp 语法做梯度优化与数值模拟
- 在浏览器 REPL 中直接试用自动微分与神经网络示例
- 需要确定性性能与精确数学计算的科学编程

## 场景标签

 · 领域:编程语言/科学计算与 AI 基础设施

## 证据(README 行号)

> L5: Eshkol is a Scheme-based programming language that unifies functional programming with native automatic differentiat
> L88: # Prerequisites: CMake 3.14+, LLVM, C17/C++20 compiler
> L117: Automatic differentiation is not a library feature—it is intrinsic to the language semantics. Eshkol provides thre

## 星数曲线

```mermaid
xychart-beta
    title "tsotchke/eshkol 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 174 --> 186
    line [175, 176, 177, 178, 182, 185]
```

2026-11-19 175 → 2026-12-18 185（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f393f434d6e2` · [字段定义](../../DATASET.md)*
