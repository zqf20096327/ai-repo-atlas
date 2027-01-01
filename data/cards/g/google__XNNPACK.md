# google/XNNPACK

⭐ 2,557 · C · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/google/XNNPACK) · 组织维护

**面向移动/服务器/Web 的神经网络算子优化库，供框架底层加速**

XNNPACK 是在 ARM、x86、WebAssembly、RISC-V 及 Hexagon 平台上运行的神经网络推理算子库，实现卷积、池化、全连接、各类逐元素与激活算子，支持 NHWC 布局及通道子集读写。它不面向深度学习从业者直接使用，而是为 TensorFlow Lite、PyTorch Mobile、ONNX Runtime Mobile、TensorFlow.js、MediaPipe 等高层框架提供低层性能原语。README 未给出安装命令，仅列出 C11/C++17/Python 3 最低构建要求，并提供基准测试数据与算法论文列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖卷积、反卷积、池化、全连接及多种逐元素/激活/量化转换算子
- 支持 ARM64/ARMv7/x86(至AVX512)/WebAssembly(含SIMD)/RISC-V/Hexagon
- NHWC 布局下支持通道子集读写，提供零开销 Channel Split/Concat
- 被 TensorFlow Lite、PyTorch Mobile、ONNX Runtime Mobile、MediaPipe 等框架用作后端原语

## 适用场景

- 为移动端或嵌入式推理框架提供 CPU 层加速原语
- 在 WebAssembly 后端中加速浏览器端模型推理
- 查询 MobileNet 等模型在 Pixel/Raspberry Pi 上的算子级基准数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: XNNPACK is a highly optimized solution for neural network inference on ARM, x86, WebAssembly, and RISC-V platforms. 

## 星数曲线

```mermaid
xychart-beta
    title "google/XNNPACK 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2507 --> 2561
    line [2511, 2514, 2515, 2517, 2520, 2521, 2523, 2524, 2525, 2526, 2527, 2528, 2531, 2532, 2535, 2539, 2541, 2543, 2546, 2547, 2548, 2550, 2551, 2552, 2554, 2557, 2557]
```

2026-12-02 2,511 → 2027-01-01 2,557（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `db57afd43f5f` · [字段定义](../../DATASET.md)*
