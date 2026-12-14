# OpenBMB/ParamMute

⭐ 64 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/OpenBMB/ParamMute) · [官网](https://passionate11.github.io/ParamMute-project-page/) · 组织维护

**为科研人员提供抑制 FFN 提升 RAG 忠实度的训练与评测框架**

NeurIPS 2025 论文的配套研究代码库：先通过可视化激活差异识别与不忠实生成相关的中深层 FFN（UA-FFNs，LLaMA3-8B 上取 K=8 层），再在训练时抑制这些层激活（支持 sft 与 input_contrastive 两种模式），并可在推理期动态调整抑制系数控制模型对参数化知识的依赖。附带修改版 transformers（src/transformers 需单独 pip install -e 安装）、评测脚本与 CoFaithfulQA/ConFiQA 基准数据，发布于 Hugging Face 的模型与数据集合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别 UA-FFNs（Top-K 激活差异层）并训练时抑制
- 推理期可动态调整 act_inhibit_ratio 控制参数化知识依赖
- 提供 CoFaithfulQA 基准与 SFT/KTO 训练模型
- 需安装仓库内修改版 transformers

## 适用场景

- 研究 RAG 知识冲突与上下文忠实性机制
- 复现论文中 CoFaithfulQA/ConFiQA 上的 context recall 结果
- 用抑制 UA-FFN 的方式微调自己的模型

## 场景标签

`模型评测` `RAG` `科研工具` `微调` · 领域:评测与运维

## 证据(README 行号)

> L51: **ParamMute** (NeurIPS 2025) makes retrieval-augmented LLMs more faithful to retrieved evidence by suppressing the 
> L55: We investigate the internal mechanisms behind unfaithful generation and identify a subset of **mid-to-deep (70%–90%
> L113: bash tune.sh

## 星数曲线

```mermaid
xychart-beta
    title "OpenBMB/ParamMute 星数(近 2 点)"
    x-axis ["2026-11-15", "2026-12-14"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-11-15 64 → 2026-12-14 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a5c2e9e71bcd` · [字段定义](../../DATASET.md)*
