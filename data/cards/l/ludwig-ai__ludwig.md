# ludwig-ai/ludwig

⭐ 11,795 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**声明式低代码深度学习框架：YAML 配置训练与微调模型**

Ludwig 是一个声明式深度学习框架，用户通过 YAML 配置文件完成模型训练、微调与部署，覆盖 LLM 微调（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA/QLoRA 等多种 PEFT 适配器、量化）、多模态与表格模型（文本/图像/音频/时序等 12 类输入）、超参搜索（Ray Tune/Optuna）与生产部署（REST API、vLLM、Ray Serve、KServe、Docker）。面向数据科学家与开发者，降低样板代码量；需 Python 3.12+，托管于 Linux Foundation AI & Data。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置驱动，零样板代码完成训练/微调/部署
- 完整 LLM 微调谱系：SFT、DPO/KTO/ORPO/GRPO、多种 PEFT 适配器与量化
- 支持文本/图像/音频/时序等 12 类输入模态与多任务学习
- 分布式训练（DDP/FSDP/DeepSpeed/Ray）与 vLLM、KServe 部署

## 适用场景

- 用自己的指令数据微调 Llama 等 LLM 并部署服务
- 用一份 YAML 完成表格分类、多模态或多任务建模
- 从单机扩展到多 GPU 或 Ray 集群训练
- 对数据集做质量检查与超参数搜索实验

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.7+ · Pydantic 2 · Transformers 5 · Ray 2.54

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 11791 --> 11798
    line [11793, 11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11795]
```

2026-11-22 11,793 → 2026-12-21 11,795（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9be61e6eeb7a` · [字段定义](../../DATASET.md)*
