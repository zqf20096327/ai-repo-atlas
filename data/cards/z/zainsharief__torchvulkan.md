# zainsharief/torchvulkan

⭐ 76 · C++ · MIT · 推送 2026-12-28 · [GitHub](https://github.com/zainsharief/torchvulkan) · [官网](https://zainsharief.github.io/torchvulkan/) · 个人维护

**为 PyTorch 注册 Vulkan 设备，让模型在任意 Vulkan 1.3 GPU 上训练运行**

通过向 PyTorch 注册原生 'vulkan' 设备，使模型可在 Vulkan 1.3 GPU（AMD、Intel Arc、NVIDIA、Apple Silicon）上训练和推理，无需安装 CUDA、ROCm 或厂商工具包。设备接口仿照 torch.cuda：用 .to("vulkan") 迁移张量，支持 autocast 混合精度、profiler 与 aot_eager 后端的 torch.compile；内置逐操作 autotuner 与流水线缓存。提供 Linux/Windows/macOS(Apple Silicon) 的 Python 3.11–3.15 预编译 wheel，依赖 PyTorch 2.16。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 PyTorch 注册 'vulkan' 设备，接口镜像 torch.cuda
- 支持 AMD/Intel Arc/NVIDIA/Apple Silicon 等 Vulkan 1.3 GPU
- 内置逐操作 autotuner（时间预算可配）与流水线/调优缓存
- macOS 打包修改版 MoltenVK，亦可切换系统 Vulkan loader

## 适用场景

- 在无 CUDA/ROCm 工具链的机器上训练 PyTorch 模型
- 在 Apple Silicon 或 Intel Arc GPU 上运行模型
- 同一份代码在不同厂商 GPU 后端间切换

## 场景标签

 · 领域:深度学习基础设施/推理与训练运行时

## 证据(README 行号)

> L10: **torchvulkan** registers a native 'vulkan' device with PyTorch. It lets you train and run models on any Vulkan 1.3
> L59: `torchvulkan` mirrors `torch.cuda` and is also available as `torch.vulkan`:
> L73: - [x] `torch.compile` with `backend="aot_eager"`

## 星数曲线

```mermaid
xychart-beta
    title "zainsharief/torchvulkan 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 38 --> 79
    line [41, 49, 54, 56, 58, 60, 62, 65, 66, 69, 70, 72, 73, 74, 76, 76]
```

2026-12-02 41 → 2027-01-01 76（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `203fd12d458f` · [字段定义](../../DATASET.md)*
