# NingyuSUN/bioai-evidence-validator

⭐ 148 · HTML · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/NingyuSUN/bioai-evidence-validator) · [官网](https://ningyusun.github.io/bioai-evidence-validator/) · 个人维护

**审计 AI 生成的生物医学声明并按用途决定是否收录**

面向生物文献策展（biocuration）场景的确定性证据校验与策略引擎：将 AI 生成的声明对照 SHA-256 固定的来源做逐字节重算校验，覆盖标识符、引文、本体 ID、HGVS、语义支持与数值边界，按 research_summary / curated_catalog / training_data 等不同用途分别给出 admit/reject/review 决策；可修复错误回馈给模型，矛盾与语义漂移直接路由给人工。提供 CLI、Python API 与 GitHub Actions 接入，Apache-2.0，临床诊断明确排除在范围之外。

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

- 5 层确定性校验管线，离线 CPU 重算（约 0.48 ms/item）
- 27 条规则码（BEV001–BEV027）区分可修复错误与需人工裁决项
- 防博弈反馈回路：判定类问题不回馈模型，precedent 只收紧不放宽
- CLI + Python API + GitHub Actions 门禁接入

## 适用场景

- 在文献策展流水线中拦截 AI 生成的错误 PMID/引文/本体 ID
- 在 GitHub Actions 中对声明记录做 PR 门禁
- 为研究摘要与人工策展目录设置不同的收录策略

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: **BioAI Evidence Validator** deterministically audits AI-generated biomedical claims against SHA-256-pinned sources
> L61: |**L4 · Per-Use Policy & Feedback**|`engine.py`, `profiles/*.yaml`, `feedback.py`|Evaluates `research_summary`, `cu

## 星数曲线

```mermaid
xychart-beta
    title "NingyuSUN/bioai-evidence-validator 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 113 --> 154
    line [116, 132, 140, 150, 151, 150, 137, 139, 140, 138, 146, 147, 148]
```

2026-11-25 116 → 2026-12-24 148（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e24d8df19965` · [字段定义](../../DATASET.md)*
