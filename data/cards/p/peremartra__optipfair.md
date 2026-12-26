# peremartra/optipfair

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/peremartra/optipfair) · [官网](https://peremartra.github.io/optipfair/) · 个人维护

**给开发者做 LLM 结构化剪枝、蒸馏与偏见分析**

面向 GLU 类 Transformer 模型的结构化剪枝库：按层重要性分析移除整层（深度剪枝）或收缩 MLP 内部维度（宽度剪枝，默认 PPM 方法），并内置知识蒸馏（交叉熵 + Skew KLD 联合损失）在剪枝后恢复性能，支持级联构建 T→M→S 模型家族。另提供基于内部激活的人口属性偏见可视化（PCA、Mean Difference、Layer Heatmap）。通过 pip 安装，运行于 NVIDIA GPU、Apple Silicon 与 CPU，配套 Colab 笔记本、CLI、HF Spaces 在线演示与可部署的 REST API 项目。是 Manning 图书《Rearchitecting LLMs》的官方配套实现。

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

- 深度剪枝（移除整层）与宽度剪枝（收缩 MLP 维度）可级联使用
- 内置知识蒸馏恢复性能，无需自定义训练循环
- 基于内部激活的模型偏见可视化分析工具
- 支持 Llama、Mistral、Gemma、Qwen 及多模态 VLM

## 适用场景

- 压缩 LLM 参数量以降低推理成本并保留性能
- 用蒸馏从大模型级联产出一系列小模型
- 检查模型内部对人口属性的处理是否存在偏见

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: Big language models are expensive to run. OptiPFair removes the parts of a model that contribute the least, then tr
> L33: Heal the pruned model with built-in **knowledge distillation**. No custom training loop needed.
> L158: `opf.distill_model()` trains the pruned model to recover performance using a combined loss (cross-entropy + Skew K

## 星数曲线

```mermaid
xychart-beta
    title "peremartra/optipfair 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-25", "2026-12-26"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-27 47 → 2026-12-26 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f92032f35c28` · [字段定义](../../DATASET.md)*
