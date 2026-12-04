# beehive-lab/TornadoVM

⭐ 1,576 · Java · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/beehive-lab/TornadoVM) · [官网](https://www.tornadovm.org) · 组织维护

**让 Java 代码 JIT 编译到 GPU 上运行的编程框架**

TornadoVM 是面向 Java 的 GPU 编程框架，支持 JDK 21-27，运行时将 Java 字节码 JIT 编译为 NVIDIA CUDA、AMD HIP、OpenCL C 和 Apple Metal (MSL) 代码，使 Java 程序可在 NVIDIA/AMD/Intel/Apple Silicon GPU、集成 GPU 与多核 CPU 上执行。提供三种编写 GPU 内核的 Java API（@Parallel、KernelContext、TileContext），可混合在同一个 TaskGraph 中；在 NVIDIA 硬件上可从纯 Java 调用 cuBLAS/cuFFT/cuDNN/cuDF 库并暴露 Tensor Core 指令。通过 SDKMAN!、Maven Central 或 JBang 获取，构建需 JDK 21+ 与 GCC/G++ ≥13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 Java API 编写 GPU 内核，可在同一 TaskGraph 中混合使用
- JIT 编译到四种后端：CUDA、HIP（实验性）、OpenCL、Metal
- 纯 Java 调用 cuBLAS/cuFFT/cuDNN/cuDF 与 Tensor Core mma.sync 指令
- 支持 Project Leyden AOT 缓存与 GraalVM native image 加速启动

## 适用场景

- 用 Java 加速机器学习与深度学习计算
- 在 GPU 上运行计算机视觉与物理仿真流水线
- 为 LangChain4j/Quarkus 提供纯 Java 的 LLM 推理 GPU 引擎
- 在消费级 GPU 上做实时光线追踪渲染

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: TornadoVM is a GPU programming framework for Java that works with JDK 21+ (currently JDK 21-27). It JIT-compiles Jav
> L84: |**cuDNN** library tasks|Deep-learning primitives through the cuDNN graph API, including fused scaled-dot-product (
> L124: TornadoVM is used to accelerate machine learning and deep learning, computer vision, physics simulations, financia

## 星数曲线

```mermaid
xychart-beta
    title "beehive-lab/TornadoVM 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1532 --> 1580
    line [1553, 1554, 1536, 1559, 1560, 1561, 1564, 1565, 1566, 1568, 1569, 1572, 1573, 1572, 1574, 1576]
```

2026-11-01 1,553 → 2026-12-04 1,576（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c850a88cb3f3` · [字段定义](../../DATASET.md)*
