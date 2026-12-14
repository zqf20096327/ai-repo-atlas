# shibing624/MedicalGPT

⭐ 5,920 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/shibing624/MedicalGPT) · 个人维护 · 中文 README

**面向医疗场景的四阶段大模型训练框架（PT/SFT/RLHF/DPO）**

MedicalGPT 是一个以医疗领域为例的大语言模型训练项目，按 ChatGPT 训练流程实现增量预训练、有监督微调、奖励建模、强化学习四阶段，并提供 DPO、ORPO、GRPO、OPD 等替代训练方法，附带 Gradio 推理界面、LoRA 合并工具和 Colab 教程。训练覆盖 LoRA/QLoRA/全参方式，README 给出各模型规模的显存估算表。项目发布多个基于 LLaMA、Baichuan 等基座微调的医疗模型权重。需要 GPU 或 --only_cpu 选项运行推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 PT、SFT、RLHF（RM+PPO）、DPO、ORPO、GRPO、OPD 全流程训练脚本
- 支持 LoRA/QLoRA/全参训练，附显存需求估算表
- 提供 Gradio 推理 Demo 与 FastAPI 服务、RAG 问答示例
- 发布多个 SFT 微调后的中文医疗模型权重（LoRA 与合并版）

## 适用场景

- 训练医疗领域的对话大模型
- 在领域语料上做增量预训练与指令微调
- 用 RLHF/DPO 流程对齐模型偏好
- 基于知识库文件做 RAG 医学问答

## 场景标签

`RAG` `微调` `模型训练` `强化学习` · 领域:知识与检索

## 证据(README 行号)

> L22: **MedicalGPT** 训练医疗大模型，实现了包括增量预训练、有监督微调、RLHF(奖励建模、强化学习训练)、DPO(直接偏好优化)
> L72: 基于ChatGPT Training Pipeline，本项目实现了领域模型--医疗行业语言大模型的训练：
> L164: |`training/`|核心训练代码，覆盖PT→SFT→RM→PPO/DPO/ORPO/GRPO全流程|训练模型|

## 星数曲线

```mermaid
xychart-beta
    title "shibing624/MedicalGPT 星数(近 16 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 5894 --> 5922
    line [5896, 5899, 5898, 5901, 5902, 5903, 5905, 5906, 5909, 5914, 5916, 5918, 5919, 5918, 5920, 5919]
```

2026-11-15 5,896 → 2026-12-14 5,919（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `76f6f4d60eee` · [字段定义](../../DATASET.md)*
