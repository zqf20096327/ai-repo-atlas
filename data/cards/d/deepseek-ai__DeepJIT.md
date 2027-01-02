# deepseek-ai/DeepJIT

⭐ 515 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/deepseek-ai/DeepJIT) · 组织维护 · 中文 README

**CUDA/昇腾内核 JIT 编译运行时：供 C++/Python 扩展嵌入**

header-only 的 C++20 JIT 运行时，面向 NVIDIA CUDA GPU 与华为昇腾 NPU：在运行时编译内核源码，通过源码/头文件哈希、编译器版本与选项生成缓存键，提供内存与磁盘缓存（含多用户/多节点共享目录）、惰性初始化，以及 compile/load/launch 的统一接口。默认接入当前 PyTorch CUDA 或 torch_npu 流，并可通过 pybind11 暴露 get_jit()。宿主需 Linux、支持 std::format 的 C++20 编译器及所选后端工具链；以头文件方式嵌入扩展使用。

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

- CUDA 与 Ascend 双后端共享同一 compile/load/launch 工作流
- 内存+磁盘内核缓存，键含源码、头文件、编译器版本与选项
- 共享缓存目录支持多用户/多进程/多节点复用编译产物
- pybind11 集成：默认使用 PyTorch CUDA / torch_npu 流

## 适用场景

- 为 C++/Python 扩展库嵌入内核 JIT 编译与缓存基础设施
- 多节点训练环境共享编译产物以减少重复编译
- 同一套接口分别构建 CUDA GPU 与昇腾 NPU 内核

## 场景标签

 · 领域:系统/编译基础设施

## 证据(README 行号)

> L3: DeepJIT is a lightweight, header-only C++20 JIT runtime for **NVIDIA CUDA GPUs** and **HUAWEI Ascend (昇腾) NPUs**. It
> L11: - **CUDA and Ascend backends:** use `deep_jit::Runtime<deep_jit::CUDA>` or `deep_jit::Runtime<deep_jit::Ascend>` wi

## 星数曲线

```mermaid
xychart-beta
    title "deepseek-ai/DeepJIT 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 479 --> 517
    line [482, 484, 489, 490, 493, 495, 496, 497, 498, 499, 500, 504, 507, 508, 509, 513, 514, 514]
```

2026-12-03 482 → 2027-01-02 514（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f5f0bcf93fb3` · [字段定义](../../DATASET.md)*
