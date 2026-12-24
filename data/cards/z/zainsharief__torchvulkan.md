# zainsharief/torchvulkan

⭐ 73 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zainsharief/torchvulkan) · [官网](https://zainsharief.github.io/torchvulkan/) · 个人维护

**为 PyTorch 注册 Vulkan 设备，在任意 Vulkan GPU 上训练运行模型**

以 pip 包形式发布的 PyTorch 后端，向 PyTorch 注册原生 `vulkan` 设备，使模型可在支持 Vulkan 1.3 的 GPU（AMD、Intel Arc、NVIDIA、Apple Silicon）上训练与推理，无需安装 CUDA、ROCm 或厂商工具链。API 镜像 `torch.cuda`：用 `.to("vulkan")` 迁移张量、`"vulkan:1"` 选卡、`torch.autocast` 混合精度。提供基准测试脚本与三个示例。限制：不支持 Inductor 编译、无 torch.distributed 后端、float64 依赖设备支持。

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

- 注册 `vulkan` 设备，API 镜像 torch.cuda 用法
- 支持 AMD / Intel Arc / NVIDIA / Apple Silicon 的 Vulkan 1.3 GPU
- macOS 打包修改版 MoltenVK；Windows AMD 可切换 LLPC 着色器编译器
- 带操作级自动调优与环境变量配置（缓存、预算、验证层）

## 适用场景

- 在没有 CUDA/ROCm 工具链的机器上训练 PyTorch 模型
- 在 Apple Silicon 或 Intel Arc 等非主流训练硬件上运行训练
- 需要统一 GPU 后端接口的跨平台深度学习部署

## 场景标签

 · 领域:深度学习基础设施/运行时

## 证据(README 行号)

> L10: **torchvulkan** registers a native 'vulkan' device with PyTorch. It lets you train and run models on any Vulkan 1.3
> L61: `torchvulkan` mirrors `torch.cuda` and is also available as `torch.vulkan`:

## 星数曲线

```mermaid
xychart-beta
    title "zainsharief/torchvulkan 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 33 --> 76
    line [36, 37, 38, 39, 40, 41, 49, 54, 56, 58, 60, 62, 65, 66, 69, 70, 72, 73]
```

2026-11-25 36 → 2026-12-24 73（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `db4e3a5ad1b4` · [字段定义](../../DATASET.md)*
