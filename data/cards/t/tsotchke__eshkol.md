# tsotchke/eshkol

⭐ 190 · C++ · MIT · 推送 2026-12-17 · [GitHub](https://github.com/tsotchke/eshkol) · [官网](https://eshkol.ai) · 个人维护

**面向科学计算与 AI 的 Scheme 方言语言，内置自动微分**

基于 Scheme 的编程语言，将函数式编程与编译器原生的自动微分结合，定位为梯度优化、数值模拟与机器学习的数学计算基础。编译到本地代码（LLVM 后端）与字节码 VM，支持 WebAssembly/WebGPU、精确有理数运算、区域化无 GC 内存管理、能力策略与 seccomp/Landlock 沙箱。提供浏览器 Playground、在线教程与安装脚本；v1.4.0 发布说明中的发布日期标注为 2026 年。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 自动微分作为语言原语：符号、前向、反向三种模式及任意阶 Taylor 展开
- LLVM 本地编译与 WebAssembly 编译（含 97 绑定的浏览器 API 与 WebGPU 张量调度）
- 区域化内存管理，无独立垃圾回收器，O(1) 分配
- macOS/Linux/Windows 官方安装脚本，SHA-256 校验

## 适用场景

- 需要精确可微分的梯度优化与数值模拟程序开发
- 在浏览器中通过 WebAssembly REPL 学习与试验 Lisp 数学编程
- 构建对资源与内存行为有确定性要求的机器学习程序

## 场景标签

 · 领域:编程语言/科学计算

## 证据(README 行号)

> L5: Eshkol is a Scheme-based programming language that unifies functional programming with native automatic differentiat
> L34: - **True automatic differentiation** - Not numerical approximation. Exact symbolic, forward-mode, and reverse-mode 
> L148: Automatic differentiation is not a library feature—it is intrinsic to the language semantics. Eshkol provides thre

## 星数曲线

```mermaid
xychart-beta
    title "tsotchke/eshkol 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 175 --> 191
    line [176, 177, 178, 182, 185, 186, 189, 190, 190]
```

2026-11-23 176 → 2026-12-22 190（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b7a8f1a9db25` · [字段定义](../../DATASET.md)*
