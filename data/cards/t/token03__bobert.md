# token03/bobert

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/token03/bobert) · [官网](https://bobert.hiyu.dev/) · 个人维护

**为 osu! 玩家生成谱面嵌入向量的模型，用于相似搜索与推荐**

BoBERT 将 osu! 四个模式（std/taiko/catch/mania）的谱面 hit object 编码为固定长度嵌入，预训练采用掩码片段重建、对比学习与难度预测，并在 osu!collector/osu!stats 共同出现数据上做线性适配，v18-mini 蒸馏至 4.7M 参数以在 CPU 上运行。模型权重发布于 Hugging Face，仓库提供 Python 编码接口、FastAPI 检索服务与 React 前端。已知限制：不含 AR/CS/OD/HP 输入，超过 4096 个物件会被截断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个模式谱面统一编码为固定尺寸嵌入（索引谱面合计约 118 万张）
- v18-mini 蒸馏至 4.7M 参数，可在 CPU 上快速运行
- 提供预训练、适配、蒸馏、评估的完整训练 CLI
- 仓库含 FastAPI 检索服务与 React web UI

## 适用场景

- 为 osu! 谱面做相似谱面搜索
- 基于嵌入的谱面推荐
- 谱面分类、聚类与打标等下游任务

## 场景标签

`模型训练` `语义搜索` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L7: BoBERT turns osu! beatmap hit objects into fixed-size embeddings across all four rulesets (`std`, `taiko`, `catch`, 
> L24: - **Distillation**: `v18-mini` (the served model) is pruned and distilled from `v18` down to 4.7M parameters (6 lay

## 星数曲线

```mermaid
xychart-beta
    title "token03/bobert 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 19, 20, 20]
```

2026-12-03 16 → 2027-01-02 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1d2a57f8dc2d` · [字段定义](../../DATASET.md)*
