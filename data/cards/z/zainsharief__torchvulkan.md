# zainsharief/torchvulkan

⭐ 69 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zainsharief/torchvulkan) · [官网](https://zainsharief.github.io/torchvulkan/) · 个人维护

**为 PyTorch 注册 Vulkan 设备后端，在任意 Vulkan 1.3 GPU 上训练运行模型**

向 PyTorch 注册原生 'vulkan' 设备，使模型可在支持 Vulkan 1.3 的 GPU（AMD、Intel Arc、NVIDIA、Apple Silicon）上训练与推理，无需安装 CUDA、ROCm 或厂商工具包。用法与 cuda 设备一致：.to("vulkan") 迁移张量与模块，支持多卡选择、autocast 混合精度与逐算子自动调优。以 pip 包分发，提供 Linux/Windows/macOS(Apple Silicon) 轮子，需 PyTorch 2.15；macOS 捆绑修改版 MoltenVK。限制包括不支持 Inductor 编译与 torch.distributed。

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

- 注册原生 'vulkan' 设备，API 与 torch.cuda 镜像（torch.vulkan）
- 覆盖 AMD、Intel Arc、NVIDIA 与 Apple Silicon GPU，无需 CUDA/ROCm 工具包
- 内置逐算子自动调优与 pipeline 缓存，可通过环境变量配置
- 提供 MLP、decoder-only transformer、ResNet-50 三个训练示例

## 适用场景

- 在无 CUDA 环境的 GPU（如 Intel Arc、Apple Silicon）上训练 PyTorch 模型
- 用统一后端在不同厂商 GPU 上复现基准实验
- 为旧有 AMD/Intel GPU 提供深度学习训练路径

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: **torchvulkan** registers a native 'vulkan' device with PyTorch. It lets you train and run models on any Vulkan 1.3
> L61: `torchvulkan` mirrors `torch.cuda` and is also available as `torch.vulkan`:
> L15: pip install torchvulkan

## 星数曲线

```mermaid
xychart-beta
    title "zainsharief/torchvulkan 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 33 --> 72
    line [36, 37, 38, 39, 40, 41, 49, 54, 56, 58, 60, 62, 65, 66, 69]
```

2026-11-19 36 → 2026-12-18 69（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3feeb21ee656` · [字段定义](../../DATASET.md)*
