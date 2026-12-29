# gilby/sioq

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/gilby/sioq) · 个人维护

**面向多厂商芯片的 LLM 权重量化容器格式与内核库**

SiOQ 提供一个 256 字节的零拷贝 mmap 权重容器格式、混合精度 MoE 量化规范、参考实现（C11 与 Zig）以及针对各代芯片的 GPU 内核。同一容器可跨 Apple Silicon（Metal NAX/SIMD）、NVIDIA（Volta 至 Blackwell）与 AMD RDNA/CDNA 打包与重排（sioq_repack.py），并提供离线静态图导出工具与预转换模型包。当前处于 v0.9.8-beta，规范与工具在 1.0 前可能变更；需从源码构建（含 Makefile、CUDA/ROCm 编译目标）。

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

- 零拷贝 mmap 权重容器格式（256 字节头，magic SIOQ0001，向后兼容 v0.5–v0.9.7 读取）
- 跨 Apple/NVIDIA/AMD 多代芯片的 tile ABI 与无损重排工具 sioq_repack.py
- 混合精度 MoE 量化规范与 C11/Zig 双实现的符合性模糊测试（229/229 用例）
- 提供 TensorFold 分支作为带 SiOQ/DynaMoE 支持的推理服务引擎

## 适用场景

- 在 Apple Silicon、NVIDIA、AMD 多类硬件上打包并服务量化后的 MoE 模型
- 为 NPU 与云端 systolic ASIC 离线导出静态图权重
- 对已有模型做低比特量化并在多芯片间分发同一容器

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L6: **SiOQ** *(pronounced "sigh-ock" — **Si**licon-**O**ptimized **Q**uantization)* is **a zero-copy mmap weight format 
> L13: - **Serving Engine (`gilby/TensorFold` fork, `sioq` branch):** forked from `ashhart/TensorFold` with native SiOQ & 
> L29:  - **`229/229` C11 (ASan+UBSan) vs Zig fail-closed conformance fuzz suite** verifying 100% identical acceptance/rej

## 星数曲线

```mermaid
xychart-beta
    title "gilby/sioq 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `183274e4667d` · [字段定义](../../DATASET.md)*
