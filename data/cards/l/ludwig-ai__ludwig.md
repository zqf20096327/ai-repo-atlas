# ludwig-ai/ludwig

⭐ 11,797 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**低代码深度学习框架：用 YAML 配置训练与微调 LLM 及多模态模型**

声明式深度学习框架，通过 YAML 配置文件与命令行完成模型训练、微调与部署，覆盖 LLM 微调（SFT、DPO/KTO/ORPO/GRPO、LoRA 系列适配器、QLoRA 量化）、多模态与表格模型（文本/图像/音频/时序等 12 种输入模态）、分布式训练（Ray、DeepSpeed、FSDP）、超参搜索（Ray Tune、Optuna）与生产部署（REST API、vLLM、KServe）。由 Linux Foundation AI & Data 托管，要求 Python 3.12+。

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

- YAML 配置零样板代码完成 LLM 微调与对齐训练（DPO/KTO/ORPO/GRPO）
- 支持 LoRA/DoRA/VeRA 等 PEFT 适配器与 4/8-bit QLoRA、torchao 量化
- 12 种输入模态的多模态与表格模型训练，含图像分割与时序预测
- 生产部署路径：FastAPI REST 服务、vLLM、Ray Serve、KServe、模型导出 ONNX

## 适用场景

- 用自有数据对 Llama 等基座模型做指令微调与偏好对齐
- 用一份 YAML 训练文本/图像/表格混合输入的分类模型
- 通过 Ray 集群在多 GPU 上分布式训练大模型
- 将训练好的模型导出为 ONNX 或部署为 REST 服务

## 场景标签

`微调` `强化学习` `模型训练` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L205: - **vLLM serving**: OpenAI-compatible API with PagedAttention and continuous batching

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 11791 --> 11798
    line [11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793, 11792, 11795, 11797, 11797]
```

2026-12-02 11,793 → 2026-12-31 11,797（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3633f4b55ab0` · [字段定义](../../DATASET.md)*
