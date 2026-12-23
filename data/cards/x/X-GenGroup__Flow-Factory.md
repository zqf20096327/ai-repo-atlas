# X-GenGroup/Flow-Factory

⭐ 777 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/X-GenGroup/Flow-Factory) · 组织维护

**面向开发者的扩散/流匹配模型统一微调框架**

Flow-Factory 是一个用于扩散与流匹配模型在线 RL 和离线微调的统一框架：通过一份配置接口选择模型、训练范式、算法与 GPU 布局，注册 20 种训练器（SFT、DPO、GRPO、DRaFT-K、蒸馏等）和 19 个模型适配器（图像、编辑、视频、音视频），支持全量权重或 LoRA、DDP/DeepSpeed ZeRO-2/FSDP2 后端以及 TP/SP/CP 并行。模型与算法在框架接口层解耦。要求 Python 3.11+ 与 PyTorch 2.11+，提供 CUDA Docker 镜像与多节点启动文档。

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

- 20 种注册训练器：SFT、DPO、GRPO、ReFL、DRaFT-K、DMD2、iTDM 等
- 19 个模型适配器覆盖图像/编辑/视频/音视频模态，声明 TP/SP/CP 路径
- DDP、DeepSpeed ZeRO-2、FSDP2 训练后端与 FSDP2×TP×CP 并行组合
- ff-prompt-enhance 命令在训练前批量重写数据集提示词

## 适用场景

- 对 SD3.5、FLUX、Qwen-Image、Wan 等模型做 LoRA 或全量微调
- 用奖励模型对图像/视频生成模型做在线 RL 优化
- 在 4/8 卡 GPU 上配置 FSDP2 与张量/序列/上下文并行训练
- 为团队统一管理多种微调算法与模型组合的实验配置

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Unified Online RL and Offline Fine-Tuning for Diffusion and Flow-Matching Models
> L18: |Training backend|DDP, DeepSpeed ZeRO-2 and FSDP2|Choose a backend|

## 星数曲线

```mermaid
xychart-beta
    title "X-GenGroup/Flow-Factory 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 752 --> 779
    line [754, 756, 759, 758, 759, 760, 761, 763, 766, 769, 770, 773, 775, 776, 777, 777]
```

2026-11-24 754 → 2026-12-23 777（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d2b02c2026f4` · [字段定义](../../DATASET.md)*
