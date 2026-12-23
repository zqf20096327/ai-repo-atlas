# Manoj7ar/LogicLoRA

⭐ 4 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Manoj7ar/LogicLoRA) · [官网](https://huggingface.co/manoj07ar/LogicLoRA-Qwen3-4B) · 个人维护

**用 QLoRA 微调 Qwen3-4B 解逻辑网格谜题的实验项目**

对 Qwen3-4B 做 5 轮递归 QLoRA 微调，训练数据由确定性 tracer 生成、经精确约束求解器逐步校验，仅保留通过校验的解题轨迹；在封闭的 300 题测试集上从基线的 2.67% 提升到 22.33% 全解率，测试集只公开 SHA-256 校验和。发布 LoRA 适配器与 Q8_0 GGUF 权重，附谜题生成器、checker、逐轮评测脚本与 Flask 仪表盘；GGUF 约 4.3 GB 可在 CPU 运行，fp16 适配器路径需 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发布 LoRA 适配器与 Q8_0 GGUF 权重（Hugging Face）
- tracer 生成解题轨迹，精确求解器逐步校验后入训练集
- 封闭测试集仅公开 SHA-256，训练代码拒绝读取
- 提供 GGUF（CPU 可跑）与 transformers+peft 两条推理路径

## 适用场景

- 复现递归 QLoRA 微调流程并在 Kaggle T4 上运行各阶段任务
- 下载 GGUF 在本地对新生成的谜题做推理并用 checker 打分
- 参考封闭测试集加哈希校验的评测设计

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A recursive QLoRA fine-tune of **Qwen3-4B** on Einstein "zebra" logic puzzles, graded by an exact constraint solver.
> L51: **2a. llama.cpp, with the GGUF** (`logiclora-qwen3-4b-round4-q8_0.gguf`, about 4.3 GB, runs on CPU), through the `l

## 星数曲线

```mermaid
xychart-beta
    title "Manoj7ar/LogicLoRA 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `fe8c7aafb3da` · [字段定义](../../DATASET.md)*
