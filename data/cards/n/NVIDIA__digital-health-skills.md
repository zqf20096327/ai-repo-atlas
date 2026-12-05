# NVIDIA/digital-health-skills

⭐ 22 · Python · NOASSERTION · 推送 2026-10-02 · [GitHub](https://github.com/NVIDIA/digital-health-skills) · 组织维护

**面向医疗 AI 的 agent 技能与临床 ASR 评测工作流指南**

NVIDIA Digital Health 维护的仓库，提供 markdown 形式的 agent skills，供支持 agentskills.io 规范的 AI 编码助手（Claude Code、Cursor、GitHub Copilot 等）消费。首批技能覆盖临床 ASR 评测全流程：环境搭建、术语整理、合成临床语音基准生成、WER/CER/KER 打分、排行榜产出与微调部署指引。技能为纯文档工作流指南，不含运行时代码，执行时使用用户自有环境与 NVIDIA API（NVCF、NeMo 容器）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个临床 ASR 技能覆盖从环境搭建到微调部署的完整阶段
- 每个技能含 SKILL.md、references 与 evals 测试用例
- KER（关键词错误率）与实体级评分等临床定制指标
- 纯文档工作流指南，不含配套运行时代码

## 适用场景

- 让 AI 编码助手按指南完成临床 ASR 模型的评测流程
- 生成合成临床语音基准数据并打分对比
- 按 NeMo 流程微调 Parakeet ASR 模型并部署

## 场景标签

`模型评测` `语音识别` `微调` · 领域:评测与运维

## 证据(README 行号)

> L5: This repository hosts **agent skills** — markdown-based workflow guides consumable by AI coding assistants (Claude C
> L7: The first set covers a **clinical ASR (automatic speech recognition) evaluation workflow**: term curation, synthetic
> L9: These skills are **docs-only workflow guides**. They do not ship companion runtime code; an agent following them wil

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/digital-health-skills 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05"]
    y-axis "stars" 10 --> 23
    line [12, 11, 13, 15, 16, 18, 19, 20, 21, 22, 22]
```

2026-11-01 12 → 2026-12-05 22（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-01 · 置信度 high · 依据 README sha `0e0e637f2e25` · [字段定义](../../DATASET.md)*
