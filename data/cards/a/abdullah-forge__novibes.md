# abdullah-forge/novibes

⭐ 14 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/abdullah-forge/novibes) · 个人维护

**给 coding agent 的数据到模型训练审计流水线，每阶段留凭据**

由 13 个 agent skill 组成的流水线：从原始数据审计、清洗、去重/PII 清除、防泄漏切分（封存测试集）、到表格 ML 或 LLM 微调、评审裁决与导出。核心机制是门控与凭据：每阶段输出行数、泄漏嫌疑、切分边界等收据，下一阶段先校验收据；测试文件被哈希进账本，改动需记录。门控脚本仅用 Python 3.10+ 标准库。v0.9.0，微调阶段与插件 eval 尚未端到端跑通。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 个 skill 覆盖审计→清洗→切分→训练→裁决→导出流水线
- 封存测试集与 Referee lock：测试文件哈希入账本，改动需留痕
- Reviewer 2 裁决生成 VERDICT.md 与 test score 徽章图
- 门控脚本仅依赖 Python 3.10+ 标准库

## 适用场景

- 让 coding agent 在我的数据上训练模型并保留可核查的过程凭据
- 审查已有 notebook 的评分是否存在泄漏与流程问题
- 在训练流程中封存测试集、防止 agent 用测试集挑模型

## 场景标签

`微调` `MLOps` · 领域:训练与推理

## 证据(README 行号)

> L9: **No vibes. Just receipts.** Agent skills that take raw data to a model you can defend:
> L15: When a coding agent trains a model, you should not have to take its word for the score. novibes gives the agent gat
> L53: |Stage|Skill|State|

## 星数曲线

```mermaid
xychart-beta
    title "abdullah-forge/novibes 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30"]
    y-axis "stars" 3 --> 15
    line [4, 6, 7, 8, 10, 11, 12, 13, 14, 14]
```

2026-12-12 4 → 2026-12-30 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef00e96c162b` · [字段定义](../../DATASET.md)*
