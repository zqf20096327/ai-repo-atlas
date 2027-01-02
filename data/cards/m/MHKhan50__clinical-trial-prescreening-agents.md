# MHKhan50/clinical-trial-prescreening-agents

⭐ 9 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/clinical-trial-prescreening-agents) · 个人维护

**临床试验预筛查多智能体原型：逐条可审计的资格评估**

ClinMatch 是一个面向临床试验预筛查的多智能体研究原型，将结构化入排标准转换为逐条可追溯的候选评估：生成逐标准的资格判定轨迹、标记缺失信息与知情同意状态，并将所有潜在候选者路由到强制人工审核环节。包含合成患者与试验方案记录、可复现 JSON 基准导出、基线与评估计划。README 附带一项真实登记库研究，用规则将 49,563 条标准分为 structured/partly/needs-a-person 三类。仅使用合成数据运行，明确声明不评估真实患者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐条标准的资格评估轨迹与证据追踪
- 缺失数据标记、同意状态检查与强制人工审核门
- 基于 ClinicalTrials.gov 数据的标准可核查性研究（49,563 条标准分类统计）
- 可复现 JSON 基准导出与评估协议

## 适用场景

- 科研场景下探索多智能体临床试验预筛查流程
- 评估电子病历结构化字段能覆盖多少入排标准
- 搭建带人工审核环节的候选筛选原型实验

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9: ClinMatch explores how agentic workflows can convert structured eligibility criteria into traceable candidate evalua
> L14: - Criterion-by-criterion eligibility trace.

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/clinical-trial-prescreening-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `89c5ced341c7` · [字段定义](../../DATASET.md)*
