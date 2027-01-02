# huggingface/community-evals

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/community-evals) · 组织维护

**给社区提交开源模型评测结果到 HuggingFace Hub 的工具**

为 HuggingFace Hub 上的开源模型仓库添加结构化评测结果的工具集：从模型卡表格提取分数、查询 Artificial Analysis API，以 `.eval_results/` YAML 格式写入，并通过 Pull Request 提交供社区复核。支持 HLE、GPQA、MMLU-Pro、GSM8K 四个基准，提供单模型添加、批量处理 Trending 模型的脚本，并附带 Claude Code 技能支持代理自动化操作。需 HF_TOKEN（PR 写权限），Artificial Analysis 源需 AA_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 HLE/GPQA/MMLU-Pro/GSM8K 四个基准的分数收录
- 评测结果以 .eval_results/ YAML 结构化格式存储并经 PR 提交复核
- 提供单模型与批量（Trending 模型）两种处理脚本
- 附带 Claude Code 技能，支持自然语言驱动的代理化评测管理

## 适用场景

- 为某个模型页面补充基准评测分数
- 批量给 Trending 模型创建评测结果 PR
- 用 Claude Code 代理自动化管理评测提交流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A repository for community-driven evaluation results for open source models on HuggingFace Hub.
> L96: This repository includes a Claude Code skill at `.claude/skills/hugging-face-evaluation/` for automated evaluation 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/community-evals 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d1872e4eea83` · [字段定义](../../DATASET.md)*
