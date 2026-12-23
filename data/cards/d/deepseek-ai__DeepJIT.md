# deepseek-ai/DeepJIT

⭐ 504 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/deepseek-ai/DeepJIT) · 组织维护 · 中文 README

**为 C++/Python 扩展作者提供 xPU 内核 JIT 编译的轻量运行时**

header-only 的 C++20 JIT 运行时，面向 C++/Python 扩展作者，在运行时编译内核源码、缓存二进制、加载到设备并启动。提供 CUDA GPU 与华为昇腾 NPU 两种后端，共享运行时配置、include 哈希、内存/磁盘缓存与惰性初始化。以头文件形式嵌入宿主扩展集成，支持多用户、多进程、多节点共享缓存目录，可对接 PyTorch 流并通过 pybind11 暴露 get_jit()。主机需 Linux、支持 std::format 的 C++20 编译器及所选后端工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CUDA 与 Ascend 双后端共用同一 compile/load/launch 工作流
- 内核缓存键包含源码、tracked includes、编译器版本与编译选项
- 支持本地与分布式文件系统上的多用户/多进程共享缓存
- 默认使用当前 PyTorch CUDA 或 torch_npu 流，经 pybind11 暴露 get_jit()

## 适用场景

- 为自定义 CUDA/Ascend 算子库嵌入运行时内核编译能力
- 多节点环境下共享已编译内核缓存，避免重复编译
- 在 C++/Python 扩展中按需编译并启动设备内核

## 场景标签

 · 领域:编译基础设施/异构计算

## 证据(README 行号)

> L3: DeepJIT is a lightweight, header-only C++20 JIT runtime for **NVIDIA CUDA GPUs** and **HUAWEI Ascend (昇腾) NPUs**. It
> L9: ## Features
> L11: - **CUDA and Ascend backends:** use `deep_jit::Runtime<deep_jit::CUDA>` or `deep_jit::Runtime<deep_jit::Ascend>` wi

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/DeepJIT 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 474 --> 506
    line [476, 477, 479, 481, 482, 484, 489, 490, 493, 495, 496, 497, 498, 499, 500, 504, 504]
```

2026-11-24 476 → 2026-12-23 504（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6f5dbd914e73` · [字段定义](../../DATASET.md)*
