# ludwig-ai/ludwig

⭐ 11,795 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**低代码深度学习框架：用 YAML 配置训练微调 LLM 与多模态模型**

Ludwig 是声明式深度学习框架，用户通过 YAML 配置文件和 CLI 命令完成模型训练、微调、预测与服务部署，无需编写样板代码。覆盖 LLM 微调（SFT、DPO/KTO/ORPO/GRPO 对齐、LoRA 系列适配器、4-bit QLoRA）、多模态与表格模型（文本/图像/音频/时序编码器）、分布式训练（Ray、DeepSpeed、FSDP）、超参优化（Ray Tune、Optuna）及部署（FastAPI REST 服务、vLLM、KServe）。需要 Python 3.12+，以 PyPI 包与 Docker 镜像分发，由 Linux Foundation AI & Data 托管。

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

- YAML 声明式配置训练/微调/部署，CLI 一条命令完成训练与预测
- LLM 对齐训练支持 DPO、KTO、ORPO、GRPO 与多种 PEFT 适配器
- 多模态输入：文本、图像、音频、时序等 12 类特征
- REST API 服务、vLLM/OpenAI 兼容服务、KServe/Kubernetes 部署

## 适用场景

- 用自有数据对 Llama 等基座模型做 LoRA/QLoRA 指令微调
- 训练表格分类、时序预测或多模态模型而少写代码
- 训练后将模型以 REST API 部署到生产环境
- 用 Ray 集群做分布式训练与超参搜索

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.11+ · Pydantic 2 · Transformers 5 · Ray 2.10+
> L33: Ludwig is hosted by the Linux Foundation AI & Data.

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 11791 --> 11798
    line [11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793, 11792, 11795]
```

2026-11-27 11,792 → 2026-12-26 11,795（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `261e012fe904` · [字段定义](../../DATASET.md)*
