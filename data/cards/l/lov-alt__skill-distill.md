# lov-alt/skill-distill

⭐ 11 · Python · MIT · 推送 2026-07-03 · [GitHub](https://github.com/lov-alt/skill-distill) · 个人维护

**为 agent 技能编写者提供技能描述 lint/diff/优化/评测的 CLI**

面向维护大量 agent 技能的开发者的 CLI 工具包：lint 按 6 个维度（触发词、长度、模糊词、作用域、负面约束、结构）给出 0-100 质量分与 A-F 等级；diff 用 Jaccard 关键词重叠及可选嵌入相似度找出互相冲突的技能描述；optimize 逐子句分解描述并去除通用噪音；bench 用自然语言查询套件输出 Hit@1/Hit@5、精确率、召回率与混淆矩阵；另有 health 审计与 init 配置生成。通过 pip 安装，支持 JSON 输出接入 CI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- lint 按六维规则加权评分，输出 0-100 分与 A-F 等级
- diff 基于关键词重叠（可选嵌入余弦相似度）检测技能描述冲突
- bench 以自然语言查询套件度量路由准确率（Hit@1/Hit@5、混淆矩阵）
- 提供 SKILL.md 供 Claude Code 自动调用本工具

## 适用场景

- 技能库超过 50 个后排查路由混淆问题
- 在 CI 中对技能描述质量做 JSON 报告检查
- 优化重叠的技能描述以提升 agent 选中正确技能的比例

## 场景标签

`模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: **skill-distill** is a CLI toolkit that helps you write clear, distinguishable skill descriptions so AI agents (Cla
> L45: ### `lint` — check description quality (with scoring)

## 星数曲线

```mermaid
xychart-beta
    title "lov-alt/skill-distill 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d8ca2497a894` · [字段定义](../../DATASET.md)*
