# allenporter/home-assistant-datasets

⭐ 294 · Jupyter Notebook · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/allenporter/home-assistant-datasets) · [官网](https://allenporter.github.io/home-assistant-datasets) · 个人维护

**面向 Home Assistant 场景的 AI 模型评测数据集集合**

该项目提供一系列数据集，用于在 Home Assistant 语境下评测 AI 模型：先通过 LLM 从种子示例与提示词生成合成的家庭与设备数据，载入 Home Assistant 并驱动设备状态变化；再让集成的对话代理（不同模型）运行数据集生成工具调用与回复，随后与 ground truth 对比或由人工标注打分，并以排行榜跟踪不同模型、提示词、工具配置随时间的变化。数据生成基于 Jupyter notebooks，评测用 pytest 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包含 assist、assist-mini、questions、intents、automations 等多套数据集
- 合成数据由少量种子示例与提示词经 LLM 生成并持久化
- 支持模型输出与 ground truth 自动对比或人工标注评分
- 提供 zero-shot blueprint/自动化生成的评测数据集

## 适用场景

- 在接入 Home Assistant 的对话代理上对比不同 LLM 的表现
- 为语音 assist 动作挑战模型的边界用例做离线评测
- 人工标注打分评估区域摘要任务的质量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This package is a collection of datasets for evaluating AI Models in the context
> L9: - Evaluate Results: Evaluate the model outputs with the ground truth (e.g. is the action correct), or humans can ann

## 星数曲线

```mermaid
xychart-beta
    title "allenporter/home-assistant-datasets 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 285 --> 295
    line [286, 287, 288, 289, 291, 292, 294, 294]
```

2026-12-04 286 → 2027-01-02 294（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2228b802c32e` · [字段定义](../../DATASET.md)*
