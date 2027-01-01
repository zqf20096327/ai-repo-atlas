# chavaliadi/benizakura

⭐ 16 · Python · 推送 2026-10-10 · [GitHub](https://github.com/chavaliadi/benizakura) · 个人维护

**面向 LLM 应用的行为回归测试与发布门禁框架**

针对 LLM 应用的评估与回归测试框架，将行为回归检测纳入 CI 流程：通过成对评估（双向评估归一化位置偏差）、基于量规的证据抽取、配对 bootstrap 置信区间与确定性发布门禁，检测 prompt/模型/检索管道变更导致的行为退化。内含人工标注校准协议（双标注者、Cohen's κ≥0.60 阈值、第三方裁决）。当前处于 Phase 3：基础设施完成，人工标注、在线实验与生产门禁均未执行，首个评估目标为 Conquer 面试模拟器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双向成对评估与位置稳定性检测（is_unstable 标记）
- 冻结的 30 案例基准，含冗长偏差、幻觉、近平局等探针
- 人工标注校准协议：κ<0.60 阻断自动化门禁
- 五种受控实验变体（pointwise 至完整架构）

## 适用场景

- 修改 prompt 或切换模型版本后检测 AI 行为是否静默退化
- 为 LLM judge 建立与人工共识对齐的校准基线
- 在 LLM 应用 CI 流程中加入带统计置信的行为门禁

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Benizakura** is a research-first evaluation and regression-testing change-gate framework designed specifically for
> L60: > **Architecture Boundary:** While Conquer serves as the initial benchmark domain, Benizakura's evaluation engine, 
> L88: Benizakura is currently at the conclusion of the implementation-heavy portion of **Phase 3**. All infrastructure, b

## 星数曲线

```mermaid
xychart-beta
    title "chavaliadi/benizakura 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-12-23 14 → 2027-01-01 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3e998bd5dc81` · [字段定义](../../DATASET.md)*
