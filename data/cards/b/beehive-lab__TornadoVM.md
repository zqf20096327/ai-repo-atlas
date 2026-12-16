# beehive-lab/TornadoVM

⭐ 1,589 · Java · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/beehive-lab/TornadoVM) · [官网](https://www.tornadovm.org) · 组织维护

**让 Java 代码在 GPU/多核 CPU 上运行的编程框架**

面向 Java 开发者的 GPU 编程框架，支持 JDK 21-27，在运行时将 Java 字节码 JIT 编译为 NVIDIA CUDA、AMD HIP、OpenCL C 和 Apple Metal (MSL) 代码，使既有 Java 程序可在 NVIDIA、AMD、Intel、Apple Silicon GPU 及多核 CPU 上执行。提供三种渐进式编程 API（@Parallel、KernelContext、TileContext）；在 NVIDIA 硬件上可从 Java 调用 cuBLAS、cuFFT、cuDNN、cuDF 等库并暴露 Tensor Core mma.sync 指令。要求 JDK 21+、GCC/G++ ≥13 及目标后端对应的驱动/工具包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JIT 将 Java 字节码编译为 CUDA/HIP/OpenCL/Metal，运行于多厂商 GPU 与多核 CPU
- 三种编程 API（@Parallel、KernelContext、TileContext）可在同一 TaskGraph 中混用
- NVIDIA 库任务：Java 直接调用 cuBLAS/cuFFT/cuDNN/cuDF 与 Tensor Core mma.sync 指令
- 支持 Project Leyden AOT 缓存与 GraalVM native image 加速启动

## 适用场景

- 将已有的 Java 计算密集代码迁移到 GPU 上运行
- 在纯 Java 中实现 LLM 推理与深度学习算子加速
- 在 Apple Silicon 或 AMD GPU 上用 Java 做 GPU 计算
- 计算机视觉、物理模拟、信号处理等 Java 高性能计算场景

## 场景标签

 · 领域:高性能计算/GPU 编程框架

## 证据(README 行号)

> L5: TornadoVM is a GPU programming framework for Java that works with JDK 21+ (currently JDK 21-27). It JIT-compiles Jav
> L124: TornadoVM is used to accelerate machine learning and deep learning, computer vision, physics simulations, financia

## 星数曲线

```mermaid
xychart-beta
    title "beehive-lab/TornadoVM 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1559 --> 1588
    line [1561, 1564, 1565, 1566, 1568, 1569, 1572, 1573, 1572, 1574, 1576, 1578, 1579, 1580, 1584, 1586, 1586]
```

2026-11-17 1,561 → 2026-12-16 1,586（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `b48c66061729` · [字段定义](../../DATASET.md)*
