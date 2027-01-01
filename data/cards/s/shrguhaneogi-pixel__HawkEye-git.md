# shrguhaneogi-pixel/HawkEye-git

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/shrguhaneogi-pixel/HawkEye-git) · [官网](https://hawkeye-git.vercel.app) · 个人维护

**面向开源维护者的 GitHub issue 智能分诊与人审自动化平台**

面向开源维护者的 GitHub issue 分诊平台：用校准后的 ML 流水线对 issue 做分类，输出置信度并对不确定样本转人工复核；附带基于 TF-IDF 余弦的重复 issue 检索、加权优先级评估、信息完整性检查与澄清问题生成。自动化采用人审闸门机制，仅执行维护者明确批准的动作，并记录审计轨迹。默认 SQLite，模型为冻结的 v1 产物；LLM 仅可写摘要，不参与分类与写授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 校准 ML 分类与置信度感知的人工复核分流
- TF-IDF 余弦相似度的重复 issue 候选检索
- 审批闸门自动化：仅执行维护者批准的动作并留审计记录
- 模型证据页公开 macro-F1、选择性准确率等指标

## 适用场景

- 为开源仓库自动分类新进 issue 并标记需人工复核的项
- 识别重复 issue 以关联已有讨论
- 按优先级信号辅助判断 issue 紧急程度
- 审批式执行打标签、评论等 GitHub 操作

## 场景标签

`工作流自动化` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L5: HawkEye-git is an AI-powered GitHub issue triage platform designed to help open-source maintainers manage incoming i
> L13: - **Intelligent Issue Classification:** Classifies incoming GitHub issues using a calibrated machine-learning pipel
> L70: |Modeling|TF-IDF + calibrated LinearSVC, TF-IDF cosine duplicate index|CPU only|

## 星数曲线

```mermaid
xychart-beta
    title "shrguhaneogi-pixel/HawkEye-git 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-31 32 → 2027-01-01 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `52c03c531e9d` · [字段定义](../../DATASET.md)*
