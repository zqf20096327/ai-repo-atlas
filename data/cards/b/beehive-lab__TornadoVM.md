# beehive-lab/TornadoVM

⭐ 1,599 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/beehive-lab/TornadoVM) · [官网](https://www.tornadovm.org) · 组织维护

**让 Java 代码 JIT 编译运行在 GPU 上的编程框架**

面向 Java 开发者的 GPU 编程框架，支持 JDK 21-27，将 Java 字节码在运行时 JIT 编译为 NVIDIA CUDA、AMD HIP、OpenCL C 和 Apple Metal 代码，覆盖 NVIDIA、AMD、Intel、Apple Silicon GPU 及多核 CPU。提供三种 Java API（@Parallel、KernelContext、TileContext）编写内核，统一经 TaskGraph 与 TornadoExecutionPlan 执行；在 NVIDIA 硬件上可从纯 Java 调用 cuBLAS/cuFFT/cuDNN/cuDF 库与 Tensor Core 指令，支持 CUDA Graph 捕获重放。经 SDKMAN! 安装，亦可经 Maven Central 引入；需 JDK 21+、GCC≥13 及对应驱动/工具包。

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

- 将 Java 字节码 JIT 编译为 CUDA/HIP/OpenCL C/Metal 四种后端内核
- 纯 Java 调用 NVIDIA 库生态（cuBLAS、cuFFT、cuDNN、cuDF）与 Tensor Core mma.sync 指令
- 三种编程 API 可混合于同一 TaskGraph 并捕获为单个 CUDA Graph
- 支持 Project Leyden AOT 缓存与 GraalVM native image 加速启动

## 适用场景

- 把现有 Java 计算密集代码加速到 GPU 上运行
- 用纯 Java 做 LLM 推理（如 jitllm 项目）
- 在 Java 中构建融合自定义内核与 cuBLAS/cuDNN 调用的混合流水线
- 在 Apple Silicon 或 AMD GPU 上以 Java 做 GPU 计算

## 场景标签

 · 领域:开发框架/异构计算

## 证据(README 行号)

> L5: TornadoVM is a GPU programming framework for Java that works with JDK 21+ (currently JDK 21-27). It JIT-compiles Jav
> L119: |🦙 **jitllm**|LLM inference (Llama 3, Qwen 3, Mistral, Phi-3, Granite, DeepSeek distills) in pure Java — **117 tok
> L124: TornadoVM is used to accelerate machine learning and deep learning, computer vision, physics simulations, financia

## 星数曲线

```mermaid
xychart-beta
    title "beehive-lab/TornadoVM 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1566 --> 1602
    line [1569, 1572, 1573, 1572, 1574, 1576, 1578, 1579, 1580, 1584, 1586, 1589, 1592, 1593, 1594, 1595, 1598, 1599, 1599]
```

2026-11-26 1,569 → 2026-12-25 1,599（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d43cee4df439` · [字段定义](../../DATASET.md)*
