# GANESH-NADKARNI/HATEMIRAGE-ICON-2026

⭐ 7 · Python · 推送 2026-11-16 · [GitHub](https://github.com/GANESH-NADKARNI/HATEMIRAGE-ICON-2026) · 个人维护

**ICON 2026 共享任务的虚假仇恨言论检测系统代码**

ICON 2026 HateMirage 共享任务的参赛系统：对英文及印地-英语混杂的虚假仇恨评论，用 QLoRA 微调的 7B 指令模型生成 Target（仇恨目标短语）、Intent（动机）与 Implication（社会后果）三类输出。训练 Mistral-7B 与 Qwen2.5-7B 两个 LoRA 适配器并上传 Hugging Face Hub，仓库提供微调、held-out 评测、测试集预测、RAG 变体与双模型合并脚本。数据不随仓库分发，需自行从共享任务仓库下载；4-bit 训练与推理需 CUDA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QLoRA 微调 Mistral-7B 与 Qwen2.5-7B 两个适配器，已发布至 Hugging Face Hub
- 每字段独立指令提示，单 epoch 训练，42M 可训练参数（约 0.58%）
- 提供微调、评测、测试预测、RAG（FAISS + e5 嵌入）与 ensemble 合并的完整脚本
- 官方测试成绩：Task A 0.7859 / Task B 0.5801（SBERT 与 ROUGE-L 均值）

## 适用场景

- 复现或研究共享任务中的虚假仇恨言论分类与推理
- 在仇恨言论数据上做 QLoRA 微调实验
- 学习 Target/Intent/Implication 多维度标注的生成式建模

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Code for our system in the **HateMirage** shared task at ICON 2026. Given a Faux Hate comment (hateful, and driven b
> L10: We fine-tune instruction-tuned 7B language models with **QLoRA** (4-bit NF4 frozen base model plus LoRA adapters), 
> L88: A CUDA GPU is needed for 4-bit training and inference. Install a CUDA build of PyTorch from <https://pytorch.org> i

## 星数曲线

```mermaid
xychart-beta
    title "GANESH-NADKARNI/HATEMIRAGE-ICON-2026 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-21 7 → 2026-12-22 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6ec1d584f1b5` · [字段定义](../../DATASET.md)*
