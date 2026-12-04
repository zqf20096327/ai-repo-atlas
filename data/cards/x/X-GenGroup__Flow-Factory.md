# X-GenGroup/Flow-Factory

⭐ 760 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/X-GenGroup/Flow-Factory) · 组织维护

**面向研究者的扩散/流匹配模型统一微调与在线 RL 框架**

通过统一配置接口训练图像、编辑、视频与音视频联合模型的微调框架：先选模型与训练目标，再选兼容的调优方法与 GPU 布局。支持 19 个注册训练器（SFT、DPO、GRPO、蒸馏等）、19 个模型适配器、LoRA/全量权重，后端支持 DDP、DeepSpeed ZeRO-2 与 FSDP2，并声明 TP/SP/CP 并行路径。需 Python 3.11+ 与 PyTorch 2.11+，从源码安装，提供 CUDA Docker 镜像。README 声明并非所有模型×算法×并行组合均经实测。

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

- 19 个注册训练器覆盖 SFT、DPO、GRPO、ReFL、DRaFT-K、蒸馏等目标
- 19 个模型适配器覆盖图像/编辑/视频/音视频模态，均声明 TP/SP/CP 路径
- DDP、DeepSpeed ZeRO-2、FSDP2 训练后端与模型自有 TP/SP、Ulysses CP 并行布局
- ff-prompt-enhance 独立步骤可用模型自带或 OpenAI 兼容服务器重写数据集提示词

## 适用场景

- 对 FLUX、Qwen-Image、Wan 等模型做 GRPO + LoRA 的在线奖励微调
- 用 SFT 或离线 DPO 在自备演示/偏好数据集上训练扩散模型
- 在 4/8 GPU 环境下按 FSDP2×TP/CP 布局做大模型并行训练
- 用 ff-prompt-enhance 预先统一重写训练数据集的提示词

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  Unified Online RL and Offline Fine-Tuning for Diffusion and Flow-Matching Models
> L18: |Training backend|DDP, DeepSpeed ZeRO-2 and FSDP2|Choose a backend|
> L202: Flow-Factory requires Python 3.11 or newer and PyTorch 2.11 or newer (which provides the native

## 星数曲线

```mermaid
xychart-beta
    title "X-GenGroup/Flow-Factory 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 732 --> 762
    line [740, 742, 734, 747, 749, 750, 751, 752, 753, 752, 753, 754, 756, 759, 758, 759, 760, 760]
```

2026-11-01 740 → 2026-12-04 760（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d924a2f83d19` · [字段定义](../../DATASET.md)*
