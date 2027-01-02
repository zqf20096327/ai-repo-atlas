# tsotchke/eshkol

⭐ 199 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tsotchke/eshkol) · [官网](https://eshkol.ai) · 个人维护

**为科研计算与 AI 提供原生自动微分的 Scheme 方言语言**

Eshkol 是基于 Scheme 的数学计算编程语言，将自动微分作为语言原语（符号、前向、反向三种模式），经 LLVM 编译为原生代码，同时支持编译到 WebAssembly 在浏览器运行。内存管理采用无 GC 的区域分配（OALR），并提供网络/TLS、能力沙箱、精确有理数线性代数、主动推理与全局工作空间等标准库模块。通过 install 脚本安装 lite SDK，或以 CMake+LLVM 从源码构建，macOS/Linux/Windows 提供 CUDA 变体。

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

- 自动微分（符号/前向/反向）为编译器原语，含任意阶 Taylor 展开
- LLVM 原生编译与 WebAssembly 字节码 VM，浏览器 Playground 可运行 REPL
- 无 GC 的确定性区域内存模型，与 C11/Fortran 2008 零拷贝互操作
- 精确数学模块与子进程沙箱（Seatbelt/seccomp/Landlock）

## 适用场景

- 在 Lisp 语法下进行基于梯度的优化与数值模拟
- 训练小型模型或求解 ODE 等科学计算任务
- 通过 WebAssembly 在浏览器中运行含自动微分的程序
- 用主动推理与逻辑编程原语构建实验性 AI 程序

## 场景标签

 · 领域:编程语言/科学计算

## 证据(README 行号)

> L5: Eshkol is a Scheme-based programming language that unifies functional programming with native automatic differentiat
> L46: - **True automatic differentiation** - Not numerical approximation. Exact symbolic, forward-mode, and reverse-mode 
> L53: - **Web platform** - Compiles to WebAssembly with a 97-binding `web-*` browser API (`lib/web/web.esk`) and WebGPU t

## 星数曲线

```mermaid
xychart-beta
    title "tsotchke/eshkol 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 175 --> 200
    line [177, 178, 182, 185, 186, 189, 190, 189, 198, 198]
```

2026-12-04 177 → 2027-01-02 198（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `db9ac9e6c35b` · [字段定义](../../DATASET.md)*
