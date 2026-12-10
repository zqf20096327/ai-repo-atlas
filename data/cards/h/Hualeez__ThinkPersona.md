# Hualeez/ThinkPersona

⭐ 10 · Python · MIT · 推送 2026-07-24 · [GitHub](https://github.com/Hualeez/ThinkPersona) · [官网](https://github.com/Hualeez/ThinkPersona) · 组织维护

**基于角色知识图谱的个性化角色扮演模型与论文复现库**

ACL 2026 论文 ThinkPersona 的官方代码与数据集仓库：从真实访谈构建 1,201 个角色知识图谱，生成含 23,401 条样本的问答-推理-回答（QRA）数据集，用 LLaMA-Factory 配 LoRA 微调出 ThinkPersona-7B 与 Interviewer（Llama-3.1-8B）两个模型，使角色扮演对话在长上下文中保持人格一致性与推理可溯源。提供图谱构建、训练、推理及 ROUGE-L/BLEU、InCharacter、个体人格一致性三类实验的完整复现脚本，仅面向研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以角色知识图谱结构化表示人生轨迹、价值观、关系与事件
- 1,201 个真实访谈构建的图谱与 23,401 条 QRA 监督样本
- LLaMA-Factory + LoRA 微调的 ThinkPersona-7B 与 Interviewer（Llama-3.1-8B）
- 提供三类基准实验（RoleBench、InCharacter、人格一致性）复现脚本

## 适用场景

- 复现 ACL 2026 论文的角色扮演实验
- 为个性化对话代理构建角色知识图谱与 QRA 训练数据
- 在 RoleBench/InCharacter 等基准上评测角色扮演模型

## 场景标签

`知识图谱` `微调` `模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L9: Large Language Models are increasingly utilized as Role-Playing Agents (RPAs) to simulate personas in interactive se
> L25: pip install -r requirements.txt
> L54: Both models are fine-tuned using LLaMA-Factory with LoRA.

## 星数曲线

```mermaid
xychart-beta
    title "Hualeez/ThinkPersona 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3351673731d1` · [字段定义](../../DATASET.md)*
