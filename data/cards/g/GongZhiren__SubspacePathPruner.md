# GongZhiren/SubspacePathPruner

⭐ 32 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/GongZhiren/SubspacePathPruner) · [官网](https://gongzhiren.github.io/SubspacePathPruner-website/) · 组织维护

**给 LLM 做推理时免训练结构化剪枝的工具**

ICML 2026 论文的配套代码库：离线阶段为每个模型训练轻量线性探针、计算注意力头重要性并识别白名单头（基础权重保持冻结）；在线阶段对场景的领域混合做诊断，数十毫秒内编译出结构化头掩码并在多轮间复用。附带 4 个模型（Qwen2.5-7B/14B、Llama-3.1-8B、Llama-2-13B）的预训练产物，可直接运行剪枝推理或用自带数据池复现离线流程。模型权重需自行从 HuggingFace 下载，单 CUDA GPU 运行，评估采用精确匹配关键词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推理时剪枝：无微调、无梯度，场景编译耗时数十毫秒
- 剪枝结果为原始冻结权重上的结构化头掩码，学习产物仅数 MB
- 自带 4 个模型的探针/头重要性/白名单产物，可开箱运行剪枝推理
- 提供离线阶段复现脚本与输入-only 数据池（无需标签）

## 适用场景

- 按场景领域对自用 LLM 生成头级剪枝掩码以降低推理开销
- 复现论文的剪枝-准确率扫描实验
- 在自己的模型上重跑探针训练与头重要性计算

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L43:  4 models Qwen2.5-7B/14B · Llama-3.1-8B · Llama-2-13B
> L46: The released code lets you **run pruned inference out of the box** using the shipped
> L101: Tested with Python 3.10+, PyTorch ≥ 2.0, Transformers ≥ 4.40, on a single CUDA GPU.
> L218: - Single-GPU by design; select the device with `--gpu`. For large models, load with

## 星数曲线

```mermaid
xychart-beta
    title "GongZhiren/SubspacePathPruner 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 31 --> 41
    line [40, 39, 34, 32, 32]
```

2026-11-23 40 → 2026-12-22 32（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6327895a4058` · [字段定义](../../DATASET.md)*
