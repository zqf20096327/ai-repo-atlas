# google/gemma.cpp

⭐ 7,126 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/google/gemma.cpp) · 组织维护

**Gemma 模型的轻量独立 C++ 推理引擎，面向研究实验**

Google 维护的 Gemma-2/Gemma-3/PaliGemma-2 极简 C++ CPU 推理实现：核心约 2K 行代码，依赖少、便于嵌入和修改，定位实验与研究而非生产部署（生产建议走 JAX/PyTorch/Transformers）。使用 Highway 库实现跨平台 SIMD，支持 fp8/bf16/NUQ 混合精度 GEMM、运行时自动调优、张量并行与权重压缩格式；含 TopK/温度采样、反向传播与 Adam 优化器。通过 CMake/Bazel 从源码构建，模型权重需从 Kaggle 或 Hugging Face 获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU-only 推理，支持 Gemma 2/3 与 PaliGemma 2 视觉语言模型
- 混合精度 GEMM（自定义 fp8、bf16、NUQ 4-bit）与运行时自动调优
- 含反向传播（VJP）与 Adam 优化器，面向研究
- 流式 C++ API、交互式 CLI 与 pybind11 Python 绑定

## 适用场景

- 在 CPU 上本地运行 Gemma 模型做文本生成或图像描述
- 研究/实验中修改推理算法与低层计算
- 以最小依赖将 Gemma 推理嵌入其他 C++ 项目

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: gemma.cpp is a lightweight, standalone C++ inference engine for the Gemma
> L45:  - CPU-only inference for: Gemma 2-3, PaliGemma 2.
> L28: gemma.cpp targets experimentation and research use cases. It is intended to be

## 星数曲线

```mermaid
xychart-beta
    title "google/gemma.cpp 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7087 --> 7129
    line [7090, 7093, 7092, 7095, 7096, 7098, 7099, 7103, 7107, 7108, 7106, 7108, 7109, 7108, 7109, 7110, 7113, 7114, 7116, 7119, 7120, 7121, 7126, 7126]
```

2026-12-02 7,090 → 2027-01-01 7,126（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `942c535d0676` · [字段定义](../../DATASET.md)*
