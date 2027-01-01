# bojieli/looped-qwen-controlled

⭐ 11 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/bojieli/looped-qwen-controlled) · [官网](https://huggingface.co/boj-pine/looped-qwen-controlled-adapters) · 个人维护

**8 个 Qwen 模型上 looped adapter 推理效果的控制实验代码与数据**

为对照实验保存代码、训练数据、逐题模型输出与图表：测试 looped adapter（冻结基座权重、训练低秩更新加门控，让中层块每 token 运行两次）能否减少模型的 thinking token。每个 looped run 配同种子同数据的 fine-tune-only 孪生对照，覆盖 8 个模型多种子。结论：Qwen3.5/3.6 上有效缩短，Qwen4 及其他模型无可复现收益；已发布的 Looped Qwen4 增益未复现。评估脚本基于 MLX 与 PyTorch + vLLM。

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

- 8 个模型、多种子、带 no-loop 孪生对照的控制实验
- 门控归零与常数替换的 test-time 消融验证因果性
- 逐题输出（jsonl：id、正确性、tokens、thinking tokens、全文）公开
- 复现已发布 Looped Qwen4 结果的三次重跑

## 适用场景

- 复现或检验 looped adapter 对推理 token 缩短的声称
- 获取 Qwen 系列在同题同预算下的逐题输出做再分析
- 学习带孪生对照的 LLM 微调实验设计

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository holds the code, training data, per-problem model outputs and figures behind the
> L13: Across eight models, a looped adapter cuts thinking reliably on only two
> L26: ("fine-tune only"). We compare stock model, fine-tune only and looped adapter on the same problems,

## 星数曲线

```mermaid
xychart-beta
    title "bojieli/looped-qwen-controlled 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 12
    line [6, 7, 9, 10, 11, 11]
```

2026-12-10 6 → 2027-01-01 11（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `712ec2505d85` · [字段定义](../../DATASET.md)*
