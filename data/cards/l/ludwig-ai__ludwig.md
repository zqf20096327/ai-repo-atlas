# ludwig-ai/ludwig

⭐ 11,798 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**低代码深度学习框架：YAML 配置训练微调 LLM 与多模态模型**

声明式深度学习框架，通过 YAML 配置文件完成模型训练、微调与部署，覆盖 LLM 微调、表格分类、多模态建模等任务。核心机制包括：SFT/DPO/KTO/ORPO/GRPO 等训练方式、LoRA 系列参数高效微调适配器、量化（QLoRA、torchao）、基于 Ray 的分布式训练与超参搜索、FastAPI REST 服务与 vLLM/Ray Serve/KServe 部署路径。要求 Python 3.12+，经 PyPI 安装，也提供预构建 Docker 镜像，由 Linux Foundation AI & Data 托管。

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

- YAML 配置驱动训练，支持 SFT 与 DPO/KTO/ORPO/GRPO 对齐训练
- PEFT 适配器（LoRA/DoRA/VeRA 等）与 4-bit QLoRA、torchao 量化
- Ray 后端分布式训练、Ray Tune 与 Optuna 超参搜索
- 部署路径含 REST API、vLLM、Ray Serve、KServe 及 HuggingFace Hub 上传

## 适用场景

- 用自有数据集对 Llama 等开源模型做指令微调或偏好对齐训练
- 在一张配置文件里训练文本/图像/音频/时序混合输入的分类模型
- 通过 Ray 集群在大规模数据上分布式训练并做超参搜索
- 训练完成后以 REST API 或 vLLM 部署模型服务

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.11+ · Pydantic 2 · Transformers 5 · Ray 2.10+
> L206: - **vLLM serving**: OpenAI-compatible API with PagedAttention and continuous batching

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11791 --> 11799
    line [11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793, 11792, 11795, 11797, 11798, 11798]
```

2026-12-04 11,796 → 2027-01-02 11,798（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f61d2646a2ac` · [字段定义](../../DATASET.md)*
