# peremartra/optipfair

⭐ 48 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/peremartra/optipfair) · [官网](https://peremartra.github.io/optipfair/) · 个人维护

**给开发者压缩 LLM 的结构化剪枝与知识蒸馏库**

Python 库，对 GLU 类 transformer 模型执行结构化剪枝：按层重要性移除整层（depth），或按 PPM 方法削减 MLP 内部神经元（width），再用内置知识蒸馏（cross-entropy + Skew KLD 组合损失）恢复剪枝后模型的性能，无需自建训练循环。另提供偏差分析工具，基于内部激活的三种可视化（PCA、Mean Difference、Layer Heatmap）考察模型对人口统计属性的处理。支持 CUDA/MPS/CPU 设备自动选择，提供 CLI、Colab notebook 及 HF Spaces 在线演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 深度剪枝基于校准数据的层重要性分析选择被移除层
- 内置知识蒸馏 API，组合损失可调（alpha/beta/temperature 等参数）
- 偏差分析基于内部激活的三种可视化方式
- 在 Qwen3.5-0.8B 上给出剪枝前后参数量与基准保留率数据

## 适用场景

- 压缩开源 LLM 以降低部署成本
- 剪枝后通过蒸馏恢复模型在基准上的表现
- 可视化检查模型内部对人口统计属性的处理方式

## 场景标签

`模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L16: >**Companion Library:** OptiPFair is the official open-source implementation for the upcoming Manning book **Rearch
> L31: Heal the pruned model with built-in **knowledge distillation**. No custom training loop needed.
> L36: Works with Llama, Mistral, Gemma, Qwen and other GLU-based models, on **NVIDIA GPUs, Apple Silicon and CPU**.

## 星数曲线

```mermaid
xychart-beta
    title "peremartra/optipfair 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-12-05", "2026-12-06"]
    y-axis "stars" 43 --> 49
    line [44, 45, 46, 47, 48, 48]
```

2026-11-06 44 → 2026-12-06 48（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `89f379311a09` · [字段定义](../../DATASET.md)*
