# ludwig-ai/ludwig

⭐ 11,797 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**低代码深度学习框架：用 YAML 配置训练与微调 LLM 及多模态模型**

Ludwig 是声明式深度学习框架，用户通过 YAML 配置文件与命令行完成 LLM 微调（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA 系列 PEFT 适配器、4-bit QLoRA 量化）、多模态与表格模型训练，无需编写样板 Python 代码。支持文本、图像、音频、时序等 12 种输入模态，提供 Ray 分布式训练、超参搜索（Ray Tune/Optuna）、REST API 服务、vLLM 部署、模型导出与 HuggingFace Hub 上传。安装要求 Python 3.12+，通过 pip 安装，提供 Docker 镜像。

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

- YAML 配置驱动训练，CLI 一行命令完成训练/预测/服务
- LLM 全谱系微调：SFT、DPO/KTO/ORPO/GRPO、多种 PEFT 适配器与量化方案
- 12 种输入模态与分布式训练（Ray、DDP/FSDP/DeepSpeed）
- 生产部署路径：REST API、vLLM、Ray Serve、KServe、ONNX 导出

## 适用场景

- 不写 Python 代码微调 Llama 等开源大模型
- 训练表格分类、图像分割、时序预测等多模态模型
- 搭建 LLM 训练到 REST API 服务与 Kubernetes 部署的流水线
- 用 AutoML 与数据质量检查快速启动数据科学项目

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L95: Ludwig supports the full LLM fine-tuning spectrum:
> L182: - **Distributed training**: HuggingFace Accelerate with DDP, FSDP, DeepSpeed (zero-code changes)

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 11791 --> 11798
    line [11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793, 11792, 11795, 11797, 11797]
```

2026-12-01 11,792 → 2026-12-30 11,797（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f39e0c0d6129` · [字段定义](../../DATASET.md)*
