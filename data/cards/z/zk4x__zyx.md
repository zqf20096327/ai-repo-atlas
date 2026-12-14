# zk4x/zyx

⭐ 75 · Rust · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/zk4x/zyx) · 个人维护

**面向多硬件的 Rust/Python 张量与机器学习库**

用 Rust 编写、提供 Python 绑定的张量库，目标是在所有硬件上运行机器学习计算。通过线性 IR 统一硬件接口，经 autotuner 选择的优化 pass 将算子编译为 C、CUDA、OpenCL、SPIR-V/Vulkan、WGSL/Tensix 等后端代码；用 e-graph 对自动生成内核与手写内核计时择优。支持 eager 模式与基于 Tape 的惰性图、autograd、e-graph 融合。核心体积约 5 MB，依赖系统可用驱动（C 编译器或 CUDA runtime）。不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台后端：C、CUDA、OpenCL、Vulkan/SPIR-V、WGPU/WGSL、Tenstorrent Tensix
- Eager 模式与 Tape（e-graph）惰性图、autograd、内核融合择优
- 镜像 PyTorch 算子 API 的线性代数覆盖，可自动融合优化
- 核心体积约 5 MB，仅依赖 libloading 与 nanoserde

## 适用场景

- 在没有官方内核支持的新兴硬件上运行张量计算
- 为边缘设备部署轻量推理/训练计算
- 用自定义内核并以 e-graph 自动择优路径获得性能
- 用 Rust 编写神经网络训练循环（nn 层与优化器 crate）

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: **ML library for your hardware**
> L55: - **Eager mode, Lazy JIT Execution** — tensor operations fuse into kernels as you write them; when fusion is no lon
> L57: - **Cross‑Platform Backends** — codegen for C, CUDA (CUDA C or PTX), OpenCL, SPIR-V (Vulkan), WGSL (WGPU), and the 

## 星数曲线

```mermaid
xychart-beta
    title "zk4x/zyx 星数(近 5 点)"
    x-axis ["2026-11-15", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14"]
    y-axis "stars" 73 --> 76
    line [74, 75, 74, 75, 75]
```

2026-11-15 74 → 2026-12-14 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `88dac36f201f` · [字段定义](../../DATASET.md)*
