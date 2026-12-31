# alesha-pro/inference-optimization-playbook

⭐ 210 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/alesha-pro/inference-optimization-playbook) · 个人维护

**本地 MoE 推理调优实验手册：226 条假设的裁决账本供人和 agent 查用**

作者记录在消费级 GPU（1-4 张 RTX 3090，专家权重可卸载到 RAM）上调优 LLM 推理的现场笔记：覆盖 226 条假设、12 个模型案例，每条含结论、量化指标与测试条件，另附 7 条负结果（失效的机制及原因）。以只读参考形式面向调优本地推理的人，同时仓库根目录本身是 agent 技能目录（SKILL.md + 2 个标准库 Python 脚本），克隆到 skills 目录即可供编码 agent 填写 situation card、按标签过滤账本。测量多为单活跃请求，仿真/计算/外部测量结果有标签区分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 226 条假设、12 个模型案例的裁决账本，含 7 条负结果
- 按机制组织的 16 章 playbook，按 regime 或症状入口检索
- 仓库根目录即 agent 技能：SKILL.md + 2 个标准库 Python 脚本，grep 标签过滤账本
- 每次测试标注 sim/calc/micro/ext/1 run，结论更新时保留旧结果

## 适用场景

- 调本地推理前先查同样条件下是否已有人试过某个机制
- 专家权重在 RAM 中的多卡 MoE 出现解码慢时按症状定位检查项
- 让编码 agent 根据我的硬件和工作负载筛选适用的实验结论
- 从零把一个新 MoE 模型跑起来（new-model-checklist）

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: My field notebook for tuning LLM inference on consumer GPUs. The ledger covers 226 hypotheses across 12 model cases,
> L63: The repo root is a skill directory: `SKILL.md`, plain markdown and 2 standard-library Python scripts.

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/inference-optimization-playbook 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 131 --> 217
    line [138, 142, 148, 153, 155, 157, 161, 188, 190, 191, 192, 195, 198, 199, 200, 201, 202, 204, 205, 206, 208, 210]
```

2026-12-02 138 → 2026-12-31 210（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `432247c4f047` · [字段定义](../../DATASET.md)*
