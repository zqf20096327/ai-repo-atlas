# mrAndreyIsachenko/tenet-lab

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mrAndreyIsachenko/tenet-lab) · [官网](https://tenet-lab.org) · 个人维护

**面向 LLM 研究者的免训练子空间权重手术与量化工具链**

Tenet Lab 提供 tenet CLI，对本地或 Hugging Face 上的 Dense/Sparse MoE/Looped MoE/VLM 检查点执行免训练 Lancet 双投影子空间手术，移除拒绝与冗余表达，并输出编辑后的 safetensors 分片、配方文件、量化脚本与 Hugging Face 模型卡；支持 CKA-GGUF/FP8/NVFP4 量化导出。项目包含 Transformer 预训练、Triton 自定义内核、GRPO 强化学习环境等八个 sprint。通过 pip 安装，另有 PyPI 包与 Hugging Face 模型集合发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tenet CLI 免训练子空间手术（<5 分钟，无 RL 基础设施）
- 输出编辑分片、lancet_recipe.json、量化脚本与 strata.toml 分层清单
- 支持 GGUF/FP8/NVFP4 量化安全导出与 llama-quantize 层保护
- 覆盖 Dense、Sparse MoE、Looped MoE 与多模态 VLM（3B–125B）

## 适用场景

- 对已发布的开源权重模型做免训练去拒绝/去冗余编辑
- 为量化部署准备量化安全的编辑后检查点
- 复现小模型预训练与 GRPO 强化学习实验

## 场景标签

`模型量化` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: **Training-free subspace weight surgery (`tenet` CLI) and quantization-safe `GGUF` / `FP8` / `NVFP4` foundry for `<t
> L18: ## Quickstart — Standalone `tenet` CLI (`pip install tenet-lab`)
> L80: **Tenet Lab** (originated as **Small Model Lab**, CLI/package `sml` & `tenet`) is an end-to-end language model syst

## 星数曲线

```mermaid
xychart-beta
    title "mrAndreyIsachenko/tenet-lab 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 6, 7, 8, 9, 10, 10]
```

2026-12-03 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ad675005a195` · [字段定义](../../DATASET.md)*
