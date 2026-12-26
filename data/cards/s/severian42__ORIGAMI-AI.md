# severian42/ORIGAMI-AI

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/severian42/ORIGAMI-AI) · [官网](https://pypi.org/project/origami-local/) · 个人维护

**本地 LLM 自训练工具：用已验证答案训练可回滚的 LoRA 适配器**

面向本地 LLM 的递归自改进训练工具：用户定义答案校验器与需保护技能，Evolve 运行练习轮次——模型尝试、校验器筛选、训练 LoRA 适配器、验证失败则整体回滚权重，并演练受保护示例以减少遗忘。支持 PyTorch 与 Apple MLX 后端，含隐藏态筛选、自适应演练、提示分类器按输入切换适配器等机制，提供 origami ui Workbench 界面与冻结模型检查工具。示例默认训练 SmolLM2-135M，安装后无需 GPU 即可运行演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型用自身通过校验的答案构建下一批训练数据，失败更新自动回滚
- 训练可移除的 LoRA 适配器，支持按输入条件启用的作用域部署
- 审计模块统计旧答案损失（如 0/130 vs 强制开启时 3/130）
- PyTorch 与 Apple MLX 双后端，提供 Workbench 界面逐步查看轮次

## 适用场景

- 让本地小模型在特定任务上通过自生成练习提升正确率
- 训练适配器后审计是否遗忘了原有正确答案
- 在 Mac 上用 MLX 本地训练 LoRA 无需云端 GPU

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: **ORIGAMI lets a local model learn from its own verified answers.** You define what counts as correct and which skil
> L7: Suppose your model gets a task right only after you show it an example. **Can it get the next one right without the 
> L58:  For ML engineers · What does ORIGAMI add to a LoRA training loop?

## 星数曲线

```mermaid
xychart-beta
    title "severian42/ORIGAMI-AI 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c14aa7b75da6` · [字段定义](../../DATASET.md)*
