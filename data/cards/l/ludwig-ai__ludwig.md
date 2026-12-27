# ludwig-ai/ludwig

⭐ 11,797 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**低代码深度学习框架：YAML 配置训练与微调 LLM 及多模态模型**

声明式深度学习框架，通过 YAML 配置文件完成模型训练、微调与部署，无需样板 Python 代码。覆盖 LLM 微调全谱系（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA 系 PEFT 适配器、QLoRA 量化）、多模态与表格模型（文本/图像/音频/时序等 12 类输入）、分布式训练（Ray、DeepSpeed、FSDP）、超参优化（Ray Tune、Optuna）与生产部署（REST API、vLLM、KServe）。由 Linux Foundation AI & Data 托管，通过 pip 安装，要求 Python 3.12+。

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

- LLM 微调全谱系：SFT、DPO/KTO/ORPO/GRPO 对齐、多种 PEFT 适配器与 4-bit QLoRA 量化
- 支持文本/图像/音频/时序等 12 类输入模态的多模态与表格模型训练
- 分布式训练（Ray、DDP、FSDP、DeepSpeed）与超参优化（Ray Tune、Optuna）
- 生产部署：FastAPI REST 服务、vLLM、Ray Serve、KServe，模型导出 SafeTensors/ONNX

## 适用场景

- 用 YAML 配置微调 Llama 等开源大模型并做 DPO/GRPO 对齐训练
- 对表格数据做分类、回归或时序预测的 AutoML 式建模
- 多模态数据（文本+图像+音频）联合训练分类或分割模型
- 将训练好的模型以 REST API 或 Kubernetes 方式部署服务

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.11+ · Pydantic 2 · Transformers 5 · Ray 2.10+

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11791 --> 11798
    line [11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793, 11792, 11795, 11797]
```

2026-11-28 11,792 → 2026-12-27 11,797（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `077601b8b93f` · [字段定义](../../DATASET.md)*
