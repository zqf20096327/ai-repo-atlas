# bryan-pakulski/munet-releases

⭐ 26 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/bryan-pakulski/munet-releases) · [官网](https://bryan-pakulski.github.io/munet-releases/) · 个人维护

**面向多厂商 GPU 的 Vulkan 神经网络训练与推理运行时**

基于 Vulkan 驱动的神经网络训练与推理引擎，覆盖 AMD、Intel、NVIDIA、Apple Silicon（经 MoltenVK）与 Android 手机，不依赖 CUDA 或 ROCm。导入 ONNX 与 PyTorch 模型并编译为融合的 Vulkan 计算内核，支持 fp32/fp16/int8/int4 精度、Python PyTorch 风格训练、多厂商混合 GPU 训练与跨机器训练池；提供 Python/Rust/C/C++ 运行时及 Android C API。仓库分发预编译二进制、用户指南与示例；引擎二进制为专有许可，无许可密钥时以评估模式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 Vulkan 1.1 GPU 上运行，无需 CUDA/ROCm
- ONNX 导入导出与 PyTorch 模型导入
- 多厂商混合 GPU 训练与跨机器训练池
- int8/int4 量化与内核自动调优（autotuning）

## 适用场景

- 在 AMD/Intel GPU 上推理 ONNX 模型
- 跨不同厂商与容量的多 GPU 训练模型
- 通过 C API 将模型集成到 Android 应用

## 场景标签

`推理引擎` `模型训练` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: MuNet is a neural-network training and inference engine for any GPU with a Vulkan driver: AMD Radeon, Intel Arc and
> L7: - PyTorch-style training in Python, on one GPU or several of mixed vendors and sizes

## 星数曲线

```mermaid
xychart-beta
    title "bryan-pakulski/munet-releases 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-03 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b01b7348b779` · [字段定义](../../DATASET.md)*
