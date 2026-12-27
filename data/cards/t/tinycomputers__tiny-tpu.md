# tinycomputers/tiny-tpu

⭐ 24 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tinycomputers/tiny-tpu) · [官网](https://tiny-tpu.vercel.app) · 个人维护

**在浏览器中实时运行并可视化 4×4 TPU 脉动阵列的教学工具**

TinyTPU 是一个可综合的 4×4 权重驻留式脉动阵列，用 SystemVerilog 编写，经 Verilator 与 Emscripten 编译为 WebAssembly 在浏览器中逐周期执行。前端（Astro + React）只读取编译后硬件二进制的调试信号总线，不做 JS 数学重实现；cocotb 测试套件对 numpy 参考模型做位精确校验。面向学习 TPU/RTL 数据流的开发者与学生，支持输入 int8 矩阵并观察每个 PE 的权重、激活与部分和，大于 4×4 的矩阵按 tile 分多趟执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可综合 SystemVerilog 4×4 脉动阵列，15 周期完成 int8 矩阵乘（int32 累加）
- RTL→Verilator→WASM 管线，浏览器运行真实编译硬件而非 JS 重实现
- cocotb + numpy 位精确金标验证（20+ 随机矩阵对）
- L1/L2/L3 渐进展示：单 MAC、完整网格、tiling

## 适用场景

- 学习脉动阵列与权重驻留数据流的工作方式
- 逐步/逐周期观察矩阵乘法在 TPU 硬件中的执行
- 将 RTL 源码直接用于 FPGA 综合工具做实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7:  A real, synthesizable 4×4 systolic array in SystemVerilog,
> L61: Enter two int8 matrices. The browser executes the actual Verilog RTL (compiled to WebAssembly) cycle-by-cycle and a
> L178: |How it works|The full RTL to Verilator to WASM to browser pipeline. Why the browser runs real compiled hardware, 

## 星数曲线

```mermaid
xychart-beta
    title "tinycomputers/tiny-tpu 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-18", "2026-12-22", "2026-12-27"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 24, 24]
```

2026-11-28 22 → 2026-12-27 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8bd25defc5d6` · [字段定义](../../DATASET.md)*
