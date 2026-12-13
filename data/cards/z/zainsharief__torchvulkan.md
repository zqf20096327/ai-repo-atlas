# zainsharief/torchvulkan

⭐ 65 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/zainsharief/torchvulkan) · [官网](https://zainsharief.github.io/torchvulkan/) · 个人维护

**为 PyTorch 注册 Vulkan 设备：任意 GPU 上无 CUDA 训练推理**

torchvulkan 是 PyTorch 的后端扩展，向 PyTorch 注册原生 'vulkan' 设备，使模型可在任何 Vulkan 1.3 GPU（AMD、Intel Arc、NVIDIA、Apple Silicon）上训练和运行，无需安装 CUDA、ROCm 或厂商工具包。用法与 cuda 设备一致：.to("vulkan")、"vulkan:1" 选卡、torch.autocast 混合精度。提供 Linux/Windows/macOS 轮子，macOS 捆绑修改版 MoltenVK；含自动调优、管线缓存与 VRAM 预算控制。限制：不支持 torch.distributed，Inductor 不可用。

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

- 注册 'vulkan' 设备，API 与 torch.cuda 镜像
- 支持 AMD/Intel Arc/NVIDIA/Apple Silicon 的 Vulkan 1.3 GPU，无需 CUDA/ROCm
- 含逐操作自动调优与管线/调优缓存机制
- macOS 捆绑修改版 MoltenVK

## 适用场景

- 在没有 CUDA/ROCm 工具链的机器上训练 PyTorch 模型
- 在 Apple Silicon 或 Intel Arc 上跑训练与推理
- 多品牌 GPU 环境下统一用一套 PyTorch 后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **torchvulkan** registers a native 'vulkan' device with PyTorch. It lets you train and run models on any Vulkan 1.3
> L61: `torchvulkan` mirrors `torch.cuda` and is also available as `torch.vulkan`:

## 星数曲线

```mermaid
xychart-beta
    title "zainsharief/torchvulkan 星数(近 16 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 31 --> 68
    line [34, 35, 36, 37, 38, 39, 40, 41, 49, 54, 56, 58, 60, 62, 65, 65]
```

2026-11-14 34 → 2026-12-13 65（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3495e37b31fc` · [字段定义](../../DATASET.md)*
