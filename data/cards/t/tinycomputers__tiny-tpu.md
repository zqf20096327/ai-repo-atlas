# tinycomputers/tiny-tpu

⭐ 24 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/tinycomputers/tiny-tpu) · [官网](https://tiny-tpu.vercel.app) · 个人维护

**浏览器中可视化运行的 4×4 脉动阵列 TPU 硬件教学工具**

TinyTPU 是一个可综合的 SystemVerilog 4×4 权重驻留脉动阵列，经 Verilator 与 Emscripten 编译为 WebAssembly，在浏览器中逐周期可视化执行 int8 矩阵乘法（14 个时钟周期完成，int32 累加）。前端 Astro + React 从编译后的硬件二进制读取信号，不做 JS 重实现；cocotb 测试对 numpy 参考模型做位精确校验。RTL 工具链在 WSL2 Ubuntu 中构建，前端随处运行。定位为理解脉动阵列与 TPU 数据流的交互式教学演示，支持单 MAC、4×4 网格与分块三个展示层级。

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

- 真实可综合 SystemVerilog RTL 编译为 WASM，浏览器逐周期运行
- 可视化信号全部来自硬件调试总线，无 JS 重实现
- cocotb 对 numpy 做位精确校验（20+ 随机矩阵对）
- L1/L2/L3 渐进展示：单 MAC、完整 4×4 网格、大矩阵分块

## 适用场景

- 交互式学习脉动阵列与权重驻留数据流如何执行矩阵乘法
- 查看 TPU 的 RTL 到 Verilator 到 WASM 到浏览器的完整编译管线
- 教学中逐步/逐周期观察 PE 权重、激活与部分和的流动

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7:  A real, synthesizable 4×4 systolic array in SystemVerilog,
> L67: The core insight: Verilator and Emscripten, chained together, turn synthesizable SystemVerilog into a WebAssembly m
> L109: |✔️ **Bit-exact golden verification**|The cocotb test suite asserts bit-exact equality between RTL output and a nu

## 星数曲线

```mermaid
xychart-beta
    title "tinycomputers/tiny-tpu 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 24, 24]
```

2026-11-26 21 → 2026-12-25 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4f86c60b15f0` · [字段定义](../../DATASET.md)*
