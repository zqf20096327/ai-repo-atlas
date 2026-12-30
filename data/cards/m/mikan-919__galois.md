# mikan-919/galois

⭐ 15 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mikan-919/galois) · [官网](https://doi.org/10.5281/zenodo.25142663) · 个人维护 · 中文 README

**给语言模型研究者的零依赖 Rust+CUDA 恒定内存架构实验引擎**

以零外部 crate 的 Rust 与手写 CUDA C++ 实现的语言模型架构研究引擎，围绕 O(1) 状态内存与动态 token 设计，包含 ICENet（byte-level、免分词器）、MES-MoE（KV + Householder TPR）、MES-KV 等子模块，覆盖三代引擎（Galois-02/03/04）与五篇预印本及一篇混合 LLM 改造技术报告。通过 nix + cargo 构建单一 galois 二进制，提供 spec/verify/chat/export/studio 子命令；所有基准在一块 16 GB RTX 5060 Ti 上测得，许可证为 MIT OR Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部 crate Rust + 自定义 CUDA C++，含解析式反向内核与 FP32/FP64 有限差分校验门
- O(1) 恒定内存架构：ICENet 免分词 byte-level、MES-MoE、MES-KV，128K 上下文 KV 仅数 MB
- MES-KV 改造流水线：冻结主干，将全局 Softmax attention 层蒸馏为恒定内存模块
- nix develop + cargo 一键构建统一 galois 二进制，含 verify/chat/export/studio 子命令

## 适用场景

- 在单张 16 GB GPU 上训练与验证恒定内存语言模型架构
- 把现有开放权重模型（LFM3/Qwen）的全局 attention 层改造为 O(1) 内存模块
- 运行 byte-level 无分词器模型的推理对话与检查点导出

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L9: **Project Galois (`galois-rs`)** is a zero-external-crate Rust + custom CUDA C++ architectural R&D engine for strict
> L23: All empirical benchmarks below are measured on a single **NVIDIA GeForce RTX 5060 Ti (16 GB VRAM, Blackwell `sm_120

## 星数曲线

```mermaid
xychart-beta
    title "mikan-919/galois 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-21", "2026-12-24", "2026-12-30"]
    y-axis "stars" 9 --> 16
    line [10, 13, 14, 15, 15]
```

2026-12-14 10 → 2026-12-30 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `25ca36adbf7b` · [字段定义](../../DATASET.md)*
