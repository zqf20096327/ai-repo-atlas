# kims6305-bjk/pareto-measurement-gates

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/kims6305-bjk/pareto-measurement-gates) · 个人维护

**为 LLM/Agent 管线的改进层提供帕累托采纳判定门**

以帕累托支配判定是否采纳（或移除）验证、重试、审查等 harness 层：在质量与运行成本两轴上对当前系统与候选做 ON/OFF 实测，输出 KEEP/REMOVE/UNRESOLVED 等六种判定，配套预注册、盲评、仪器检定（检出的回收率 81.8%）等测量纪律。含本地网页版 Pareto Frontier Lab，仅用 Python 标准库、纯本机运行；其自研主探针 P1 在自家门控中被判废弃，仓库复用价值在判定流程本身。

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

- 帕累托支配判定门：KEEP/REMOVE/TEST_THIN/UNRESOLVED 等六种裁决
- 本地网页版 Pareto Frontier Lab，四象限地图加 95% 置信区间判定
- 测量纪律：预注册题集、盲评 LLM judge、三判多数决与仪器检定
- 主探针 P1 被自家门控判废弃，公开 A/B 原始数据可复现

## 适用场景

- 决定是否给 Agent/LLM 管线新增验证或重试层
- 评估关闭既有 harness 层是否会降低质量
- 以固定评测集与置信区间比较提示词或技能改动

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: > 대상: 에이전트·LLM 파이프라인에 하네스 레이어를 더 쌓기 전에 실측으로 채택 여부를 가리고 싶은 사람.
> L29: **도메인 독립 하네스 다이어트 게이트**입니다. validator·retry·reviewer·safety filter·

## 星数曲线

```mermaid
xychart-beta
    title "kims6305-bjk/pareto-measurement-gates 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-05 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `20b9b5b6986f` · [字段定义](../../DATASET.md)*
