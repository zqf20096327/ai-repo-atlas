# deepseek-ai/DeepJIT

⭐ 504 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/deepseek-ai/DeepJIT) · 组织维护 · 中文 README

**为 C++/Python 扩展作者提供 CUDA/昇腾内核的 JIT 编译运行时**

以 header-only C++20 库形式提供的 xPU 内核 JIT 运行时，面向编写 C++/Python 扩展的开发者。它在运行时编译内核源码、缓存二进制（内存与磁盘）、加载到设备并启动；CUDA 与昇腾两后端共享同一套 compile/load/launch 接口、缓存与延迟初始化机制，支持多用户/多节点共享缓存目录与 SGID 权限管理，并集成 PyTorch 的 CUDA 或 torch_npu 流，通过 pybind11 暴露 get_jit()。需嵌入宿主扩展构建，无独立安装包；缓存预热与 Python 编译 API 尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- CUDA 与昇腾双后端共享同一 compile/load/launch 工作流
- 内核缓存：内存复用与磁盘 artifact，缓存键含源码、头文件、编译器版本与依赖签名
- 本地与分布式文件系统共享缓存，支持多用户/多进程/多节点
- PyTorch 集成：默认使用当前 CUDA 或 torch_npu 流，pybind11 注册 get_jit()

## 适用场景

- 为 CUDA/昇腾扩展在运行时编译并缓存内核，省去预编译产物分发
- 多节点训练集群共享一份已编译内核缓存目录
- 让内核库只关注设备代码，JIT 基础设施交给 DeepJIT 处理
- 在 pybind11 扩展中直接向 Python 暴露同一运行时对象

## 场景标签

 · 领域:AI 基础设施/内核编译运行时

## 证据(README 行号)

> L3: DeepJIT is a lightweight, header-only C++20 JIT runtime for **NVIDIA CUDA GPUs** and **HUAWEI Ascend (昇腾) NPUs**. It
> L11: - **CUDA and Ascend backends:** use `deep_jit::Runtime<deep_jit::CUDA>` or `deep_jit::Runtime<deep_jit::Ascend>` wi
> L15: - **PyTorch integration:** use the current PyTorch CUDA or `torch_npu` stream by default, and expose the configured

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b474ceb571d2` · [字段定义](../../DATASET.md)*
