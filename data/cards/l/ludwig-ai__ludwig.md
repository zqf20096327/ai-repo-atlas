# ludwig-ai/ludwig

⭐ 11,792 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**低代码深度学习框架：用 YAML 配置训练微调 LLM 与多模态模型**

声明式深度学习框架，通过 YAML 配置文件和 CLI 命令完成模型训练、微调与部署，覆盖 LLM 微调（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA 类 PEFT 适配器、4-bit QLoRA 量化）、多模态与表格分类、时序预测、图像分割等任务。训练侧支持 Ray 分布式、超参搜索（Ray Tune/Optuna）与 AutoML；部署侧提供 FastAPI REST 服务、vLLM 服务、Ray Serve/KServe 及 HuggingFace Hub 导出。需 Python 3.12+，提供 Docker 镜像。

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

- YAML 配置驱动，ludwig train/predict/serve 全流程 CLI
- LLM 全谱微调：SFT、DPO/KTO/ORPO/GRPO、多类型 LoRA 适配器与量化
- 多模态输入：文本/图像/音频/时序等 12 种特征类型
- 部署通道：REST API、vLLM、Ray Serve、KServe、ONNX 导出

## 适用场景

- 用自己的数据对 Llama 等基座模型做指令微调与对齐训练
- 零样板代码搭建表格/多模态分类模型
- 把训练好的模型通过 REST API 或 vLLM 提供服务
- 用 Ray 集群做分布式训练与超参搜索

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L173: - **Distributed training**: HuggingFace Accelerate with DDP, FSDP, DeepSpeed (zero-code changes)
> L193: - **REST API**: FastAPI server with Prometheus metrics and structured logging (`ludwig serve`)

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11791 --> 11798
    line [11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793, 11792]
```

2026-11-26 11,792 → 2026-12-25 11,792（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ab9a38e0a5a1` · [字段定义](../../DATASET.md)*
