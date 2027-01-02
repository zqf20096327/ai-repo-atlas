# Ramakm/llm-finetuning

⭐ 4 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Ramakm/llm-finetuning) · 个人维护

**学习者的 LLM 微调教程：14 个可在笔记本 CPU 上运行的项目**

围绕同一虚构客服工单任务组织的 LLM 微调教程仓库，包含 14 个项目与配套 Jupyter notebook，覆盖训练循环、LoRA/QLoRA、DPO/GRPO/PPO、多 GPU 训练、量化与 GGUF、OpenAI 风格推理服务、RAG 与 Kubernetes 部署。使用 SmolLM2-135M 模型，全部结果在 M5 Mac CPU 上产出，无需 GPU 与 API key。MIT 许可，个人维护者，另附 PDF 学习笔记与练习 notebook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个项目覆盖从训练循环到部署的完整链路
- 基于 SmolLM2-135M，可在笔记本 CPU 上分钟级训练
- 先手写核心思想再过渡到 TRL/PEFT 等库
- 项目间模型产出相互衔接，形成学习路径图

## 适用场景

- 我想从零开始学习 LLM 微调的完整流程
- 在无 GPU 的笔记本上动手跑通 LoRA、DPO 等技术
- 了解量化、推理服务与部署的实践细节

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L3:  Complete LLM fine-tuning notebooks and Python files, from the first training loop to a served model.
> L27: The model is SmolLM2-135M, small enough to train on a laptop CPU in minutes. Before training it gets 0% of the tick

## 星数曲线

```mermaid
xychart-beta
    title "Ramakm/llm-finetuning 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `203f9004c564` · [字段定义](../../DATASET.md)*
