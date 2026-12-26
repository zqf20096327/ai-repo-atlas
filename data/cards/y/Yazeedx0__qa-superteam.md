# Yazeedx0/qa-superteam

⭐ 8 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Yazeedx0/qa-superteam) · 个人维护

**给编码 agent 装上一套证据先行的 QA 工程团队技能**

以 Agent Skills 与插件形式分发的 QA 工作流集合：33 个技能、12 个专家 agent（QA Lead 委派有界任务）与 qast 执行工具。核心机制包括：测试经由 qast 包装真实工具运行并记录七种状态、bug 须由另一个 agent 独立复跑才能标记 CONFIRMED、证据只写一次并做脱敏与 sha256 哈希、发布判定由确定性策略引擎输出 PASS/REVIEW_REQUIRED/BLOCK。默认只读、仅本地目标。需 Python 3.11+，无运行时依赖；技能层经 npx skills 安装到 70+ 编码 agent。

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

- qast 包装真实测试工具执行并记录七种状态，无运行则不得声称通过
- bug 须由不同 agent 独立复跑测试失败后才可标记 CONFIRMED
- 确定性策略引擎给出 PASS/REVIEW_REQUIRED/BLOCK，CI 中以退出码区分
- 证据只写一次、秘密脱敏并哈希；默认只读、仅本地目标

## 适用场景

- 让编码 agent 对 PR 做基于真实执行的回归审查并拦截发布
- 对仓库做全量 QA 审计并生成带证据的报告
- 评估 LLM/RAG/agent 系统的通过率
- 复现并独立验证 bug 报告

## 场景标签

`编码 Agent` `代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3:  Turn your coding agent into an evidence-first QA engineering team.
> L171: |`src/qa_superteam/`|`qast`: execution adapters, evidence store, verification gates, policy engine, reports (CLI r

## 星数曲线

```mermaid
xychart-beta
    title "Yazeedx0/qa-superteam 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 9
    line [4, 5, 7, 8, 8]
```

2026-12-09 4 → 2026-12-26 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `14c0084e28e5` · [字段定义](../../DATASET.md)*
