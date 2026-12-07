# ludwig-ai/ludwig

⭐ 11,796 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**声明式深度学习框架：用 YAML 配置训练微调 LLM 与多模态模型**

Ludwig 是声明式深度学习框架，用户通过 YAML 配置文件和 CLI 命令完成模型训练、微调与部署，覆盖 LLM 指令微调（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA 系列 PEFT 适配器、量化 QLoRA）、多模态分类（文本/图像/音频/时序等多种输入特征类型）、时序预测、图像分割等任务。训练基础设施支持 HuggingFace Accelerate 分布式、Ray 集群、混合精度；部署提供 REST API、vLLM serving、Ray Serve、KServe 及模型导出。由 Linux Foundation AI & Data 托管，经 PyPI 安装，要求 Python 3.12+。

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

- YAML 配置驱动，零样板代码训练/微调/部署模型
- LLM 微调全流程：SFT、DPO/GRPO 对齐、LoRA/QLoRA、多适配器 PEFT、VLM 微调
- 支持 Ray 分布式训练、vLLM serving、KServe/Kubernetes 部署
- 超参优化（Ray Tune/Optuna）、AutoML、数据集质量检查与 70+ 内置基准数据集

## 适用场景

- 用配置文件微调 Llama 等开源 LLM，无需编写训练循环
- 训练文本/图像/表格混合输入的多模态分类模型
- 在 Ray 集群上分布式训练大规模数据集
- 导出 ONNX/SafeTensors 并部署为 REST API 服务

## 场景标签

`微调` `模型训练` `强化学习` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.7+ · Pydantic 2 · Transformers 5 · Ray 2.54

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11777 --> 11798
    line [11778, 11793, 11792, 11791, 11790, 11791, 11790, 11791, 11793, 11791, 11793, 11792, 11793, 11792, 11793, 11796, 11797, 11796, 11796]
```

2026-11-07 11,778 → 2026-12-07 11,796（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9db5ffa97459` · [字段定义](../../DATASET.md)*
