# NingyuSUN/bioai-evidence-validator

⭐ 137 · HTML · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/NingyuSUN/bioai-evidence-validator) · [官网](https://ningyusun.github.io/bioai-evidence-validator/) · 个人维护

**给生物文献策展流程校验 AI 生成声明证据的门控引擎**

面向 AI 辅助生物医学文献策展的确定性校验与策略引擎：将 AI 生成的声明对照 SHA-256 固定的来源逐条审计，按用途（research_summary/curated_catalog/training_data）独立判定准入、拒绝或转人工。核心机制为 5 层流水线——LinkML 记录契约、六个离线来源 grounders、语义支持守卫、带防博弈反馈回路的逐用途策略、含 Krippendorff's α 的分级参考层；不可修复的冲突直送人工，可修复错误返回精确替换 ID。提供 PyPI 包、CLI、Python API 与 GitHub Actions 门控，离线复算在本地 CPU 运行。临床诊断用途声明在范围之外。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 5 层确定性校验流水线，27 条规则码，逐用途准入判定
- SHA-256 快照固定来源，离线字节级复算（本地 CPU，0.48 ms/item）
- 可修复错误返回精确替换 ID，冲突与语义漂移直送人工
- 提供 CLI、Python API 与 GitHub Actions PR 门控

## 适用场景

- 在文献综述/策展目录中拦截 AI 生成的错误 PMID、错误术语或伪造引文
- 将声明校验嵌入 CI 对策展记录 YAML 做 PR 门控
- 按下游用途区分准入策略并保留 SHA-256 审计痕迹

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: **BioAI Evidence Validator** deterministically audits AI-generated biomedical claims against SHA-256-pinned sources
> L52: **LinkML is only Layer 1 (the typed record contract).** A **5-layer deterministic verification pipeline** separates
> L61: |**L4 · Per-Use Policy & Feedback**|`engine.py`, `profiles/*.yaml`, `feedback.py`|Evaluates `research_summary`, `cu

## 星数曲线

```mermaid
xychart-beta
    title "NingyuSUN/bioai-evidence-validator 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-16", "2026-12-17"]
    y-axis "stars" 85 --> 157
    line [91, 93, 108, 109, 116, 132, 140, 150, 151, 150, 137, 137]
```

2026-11-18 91 → 2026-12-17 137（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `37ec51ec54d2` · [字段定义](../../DATASET.md)*
