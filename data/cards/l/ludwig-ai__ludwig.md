# ludwig-ai/ludwig

⭐ 11,794 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**声明式低代码深度学习框架：用 YAML 训练微调 LLM 与多模态模型**

Ludwig 是一个声明式深度学习框架，用户通过 YAML 配置文件完成模型训练、微调、预测与部署，无需编写训练循环代码。覆盖 LLM 微调全流程（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA 系列 PEFT、4-bit QLoRA、torchao 量化）、多模态/表格模型（文本、图像、音频、时序等 12 种输入模态）、分布式训练（DDP/FSDP/DeepSpeed、Ray 后端）、超参优化（Ray Tune、Optuna）与生产部署（REST API、vLLM serving、Ray Serve、KServe、ONNX 导出）。面向数据科学家与开发者，由 Linux Foundation AI & Data 托管，要求 Python 3.12+。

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

- YAML 配置即整个程序，零样板代码完成训练/预测/部署
- LLM 微调全谱支持：SFT、DPO/KTO/ORPO/GRPO、LoRA/DoRA/VeRA/PiSSA、QLoRA、torchao QAT
- 12 种输入模态与多种编码器/组合器，支持多任务与图像分割
- 训练基础设施可从笔记本切换到多 GPU/Ray 集群，仅改 backend 配置

## 适用场景

- 用 LoRA/QLoRA 微调 Llama 等开源 LLM 做指令跟随
- 对表格数据做分类预测并自动搜索超参数
- 训练文本、图像、音频混合输入的多模态模型
- 将训练好的模型导出并通过 REST API 或 KServe 部署

## 场景标签

`微调` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.7+ · Pydantic 2 · Transformers 5 · Ray 2.54
> L184: - **vLLM serving**: OpenAI-compatible API with PagedAttention and continuous batching

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11791 --> 11798
    line [11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794]
```

2026-11-24 11,792 → 2026-12-23 11,794（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `41dc296738d1` · [字段定义](../../DATASET.md)*
