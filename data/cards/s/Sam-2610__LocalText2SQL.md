# Sam-2610/LocalText2SQL

⭐ 6 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Sam-2610/LocalText2SQL) · [官网](https://huggingface.co/Sam-2610/Llama-3.2-3B-Text2SQL-QLoRA) · 个人维护

**QLoRA 微调 Llama-3.2-3B 做 text-to-SQL 的项目**

对 Llama-3.2-3B-Instruct 做 QLoRA 微调，使模型将自然语言问题与数据库 schema 转为 SQLite 查询；评测方式为实际执行生成的 SQL 并比较返回行。数据来自 gretelai/synthetic_text_to_sql，训练 600 条、测试 150 条按难度分层；微调后在留出集执行准确率从 53% 升至 69%。LoRA adapter 权重发布在 Hugging Face，可不经训练直接加载推理；附完整复现脚本与局限性说明。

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

- 以 SQL 实际执行结果作为评测标准（execution accuracy）
- LoRA adapter 权重发布于 Hugging Face，可直接加载
- 仅训练 0.75% 参数，单张 Colab T4 约 15.5 分钟完成训练
- 训练/测试数据按 easy/medium/hard 三档难度平衡分层

## 适用场景

- 复现并研究 QLoRA 在 text-to-SQL 任务上的微调流程
- 加载已发布 adapter 做自然语言到 SQLite 查询的推理
- 参考基于执行结果对模型进行评测的方法

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Fine-tunes **Llama-3.2-3B-Instruct** with **QLoRA** so it turns a question and a database schema into a SQLite query
> L25: ## Reproduce (needs an NVIDIA GPU; tested on a free Colab T4)

## 星数曲线

```mermaid
xychart-beta
    title "Sam-2610/LocalText2SQL 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-10 3 → 2026-12-19 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3e2018125f07` · [字段定义](../../DATASET.md)*
