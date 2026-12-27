# phaethix/inkstone

⭐ 19 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/phaethix/inkstone) · [官网](https://phaethix.github.io/inkstone/) · 个人维护

**小说转漫画的垂直 Agent：模型主导、预算受限、可断点续跑的生产流水线**

本地优先的垂直漫画生产 Agent：输入 txt 小说与 Agnes API key，模型每回合选择一个生产步骤（规划→角色/视觉圣经→绘制→VLM 审稿重绘→排版→导出），循环层负责预算硬停、人工门禁与 checkpoint 恢复。跨章节合并 visual_bible.json 以保持角色一致性，提供 19 项指标的离线评估（inkstone eval --strict）与可选的编剧/画师/排版/审稿四角色 --team 模式。默认免 GPU，导出 PDF/CBZ/PNG。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Director loop：模型逐步决策，循环层管理预算、门禁与 checkpoint
- 跨章节 Visual Bible 合并角色特征以维持一致性
- --image-budget 硬停 + 人工门禁拒绝导出 + 同 --out 断点续跑
- 19-metric 离线评估，缺失证据记为 absent

## 适用场景

- 把长篇小说批量转成角色一致的漫画 PDF/CBZ
- 长篇制作中途失败后从 checkpoint 恢复继续
- CI 中用离线 eval 对提交的运行结果做回归打分

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: **Inkstone is a local-first vertical comic-production Agent.** Give it a raw
> L22: default. This is a vertical Agent, not a framework — the pipeline is the
> L35: - **Director loop.** `inkstone agent` lets the model choose one production

## 星数曲线

```mermaid
xychart-beta
    title "phaethix/inkstone 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-28 18 → 2026-12-27 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `841ae24c7533` · [字段定义](../../DATASET.md)*
