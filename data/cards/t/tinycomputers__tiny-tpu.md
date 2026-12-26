# tinycomputers/tiny-tpu

⭐ 24 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tinycomputers/tiny-tpu) · [官网](https://tiny-tpu.vercel.app) · 个人维护

**在浏览器中实时可视化运行的 4×4 TPU 脉动阵列教学工具**

TinyTPU 将一个可综合的 SystemVerilog 4×4 权重固定脉动阵列经 Verilator 与 Emscripten 编译为 WebAssembly，在浏览器中逐周期执行并动画展示每个 PE 的权重、激活与部分和，信号直接来自编译后的硬件二进制而非 JavaScript 重实现；cocotb 测试套件将 RTL 输出与 numpy 参考模型做位精确校验。面向学习 TPU 工作原理的人，支持单 MAC、完整阵列与大于 4×4 矩阵分块三级视图，构建 RTL 部分依赖 WSL2 Ubuntu 工具链。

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

- 可综合 SystemVerilog RTL 编译为 WASM 在浏览器逐周期运行
- cocotb + numpy 位精确验证（20+ 随机矩阵对）
- L1/L2/L3 渐进展示：单 MAC、4×4 阵列、矩阵分块
- int8 输入、int32 累加，15 周期完成 4×4 矩阵乘

## 适用场景

- 学习脉动阵列与权重固定数据流的逐周期行为
- 查看真实 RTL 硬件信号驱动的可视化而非动画演示
- 作为 RTL→Verilator→WASM→浏览器流水线的参考实现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7:  A real, synthesizable 4×4 systolic array in SystemVerilog,
> L61: Enter two int8 matrices. The browser executes the actual Verilog RTL (compiled to WebAssembly) cycle-by-cycle and a
> L67: The core insight: Verilator and Emscripten, chained together, turn synthesizable SystemVerilog into a WebAssembly m

## 星数曲线

```mermaid
xychart-beta
    title "tinycomputers/tiny-tpu 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 24, 24]
```

2026-11-27 22 → 2026-12-26 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d3c0d17272a3` · [字段定义](../../DATASET.md)*
