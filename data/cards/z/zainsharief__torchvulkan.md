# zainsharief/torchvulkan

⭐ 74 · C++ · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zainsharief/torchvulkan) · [官网](https://zainsharief.github.io/torchvulkan/) · 个人维护

**为 PyTorch 注册 Vulkan 设备后端，让任意 Vulkan 1.3 GPU 可训练模型**

以 pip 包形式向 PyTorch 注册原生 'vulkan' 设备：通过 .to("vulkan") 移动张量与模型、"vulkan:1" 选卡、autocast 混合精度，API 镜像 torch.cuda。支持 AMD、Intel Arc、NVIDIA 与 Apple Silicon 等 Vulkan 1.3 GPU，无需安装 CUDA/ROCm 或厂商工具链；macOS 捆绑修改版 MoltenVK。附带 MLP/LLM/ResNet-50 示例、基准脚本与 autotuning、流水线缓存等环境变量；不含 torch.distributed，torch.compile 仅支持 aot_eager。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册 'vulkan' 设备，API 镜像 torch.cuda（.to("vulkan")、"vulkan:1"、autocast）
- 覆盖 AMD/Intel Arc/NVIDIA/Apple Silicon 的 Vulkan 1.3 GPU，无需 CUDA/ROCm 工具链
- macOS 捆绑修改版 MoltenVK；提供自调优与流水线缓存等环境变量
- 附 MLP、decoder-only transformer、ResNet-50 三个训练示例与基准复现脚本

## 适用场景

- 在没有 CUDA/ROCm 支持的 GPU 上训练和运行 PyTorch 模型
- 在 Apple Silicon 或 Intel Arc 上做混合精度训练
- 复现 README 中的基准测试或运行示例模型

## 场景标签

 · 领域:深度学习框架/计算后端

## 证据(README 行号)

> L10: **torchvulkan** registers a native 'vulkan' device with PyTorch. It lets you train and run models on any Vulkan 1.3
> L29: Wheels are available for Python 3.11–3.15 on Linux and Windows (x86_64) and macOS (Apple Silicon), and require PyTo

## 星数曲线

```mermaid
xychart-beta
    title "zainsharief/torchvulkan 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 36 --> 77
    line [39, 40, 41, 49, 54, 56, 58, 60, 62, 65, 66, 69, 70, 72, 73, 74, 74]
```

2026-11-29 39 → 2026-12-28 74（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `172028f0ab74` · [字段定义](../../DATASET.md)*
