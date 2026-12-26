# abdullah-forge/novibes

⭐ 14 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/abdullah-forge/novibes) · 个人维护 · 中文 README

**给编码 Agent 用的 ML 流水线技能包：每阶段留凭据防数据泄漏**

一组装载到编码 Agent（Claude Code 等）的技能，覆盖从原始数据到可交付模型的流程：数据审计、清洗、PII 脱敏、密封测试集的无泄漏切分、表格基线与 LLM SFT/微调计划、迭代改进与最终裁决。机制上每阶段写 receipt，下一阶段先校验 receipt；测试文件与评测脚本哈希入账本，改动需记录原因，可由 Claude Code Stop hook、git pre-commit 或 GitHub Action 报告。门检查仅用 Python 标准库实现。作者声明 v0.9.0，微调相关阶段尚未端到端跑通。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每阶段写 receipt、下一阶段校验的门控机制，适配任意编码 Agent
- 密封测试集与 Referee lock：测试/评测文件哈希入账本，改动需记录
- 13 个技能覆盖审计、清洗、切分、表格与 LLM 微调到导出
- 门检查仅依赖 Python 3.10+ 标准库

## 适用场景

- 让编码 Agent 在我的数据上训练模型时强制执行无泄漏切分
- 审查已有 notebook 的分数是否存在泄漏或乱序运行
- 在表格 ML 或 LoRA 微调项目中留下可审计的过程记录

## 场景标签

`模型评测` `微调` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L9: **No vibes. Just receipts.** Agent skills that take raw data to a model you can defend:
> L15: A coding agent can clean data, train a model and report a great score in one sitting. Often the score is wrong: a c
> L39: Then ask it to train a model on your data; it starts with `novibes-start`. Other agents: copy the `skills/novibes-*

## 星数曲线

```mermaid
xychart-beta
    title "abdullah-forge/novibes 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 15
    line [4, 6, 7, 8, 10, 11, 12, 13, 14, 14]
```

2026-12-12 4 → 2026-12-26 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f941ee8589f4` · [字段定义](../../DATASET.md)*
