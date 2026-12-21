# dial481/locomo-audit

⭐ 24 · Python · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/dial481/locomo-audit) · [官网](https://github.com/snap-research/locomo/) · 个人维护

**LoCoMo 基准与 EverMemOS 评测的第三方审计报告集**

对 LoCoMo 长上下文基准数据集及 EverMemOS 评测框架的独立审计仓库：以结构化报告形式记录数据集金标答案错误（1,540 题中 99 题）、统计效度问题、token 成本表述差异、LLM 评审宽松度及第三方复现失败等发现，每条结论附可验证来源。仓库按目录组织原始数据集（SHA256 校验）、评测配置与各分项审计文档，提供 SHA256 校验脚本。受众为从事长上下文记忆系统评测的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 156 项系统审计发现（99 项影响得分、57 项仅涉及引用）
- 原始数据集 byte-for-byte 匹配上游并提供 SHA256 校验脚本
- 各分项审计文档（统计效度、token 效率、复现性等）附来源链接

## 适用场景

- 复现 LoCoMo 基准结果前核对数据集已知问题
- 评估长上下文记忆系统评测方法的可靠性
- 查阅基准金标答案错误的完整清单

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Independent audit of the LoCoMo (Long-Context Modeling) benchmark and the EverMemOS evaluation framework. Findings c
> L39: This audit builds on errors first reported in snap-research/locomo#27 (29 errors). Our systematic audit found 156 t

## 星数曲线

```mermaid
xychart-beta
    title "dial481/locomo-audit 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-22 23 → 2026-12-21 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a18aedd9d2eb` · [字段定义](../../DATASET.md)*
