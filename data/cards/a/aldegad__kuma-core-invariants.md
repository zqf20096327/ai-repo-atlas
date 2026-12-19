# aldegad/kuma-core-invariants

⭐ 43 · JavaScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/aldegad/kuma-core-invariants) · [官网](https://github.com/aldegad/alex-core-invariants) · 个人维护

**AI 辅助工程八条不变量：单一权威策略库，供其他仓库引用**

一个面向 AI 辅助工程的小型规范策略仓库，将八条固定不变量（SSoT、SoC/SRP、一致性、原子性、幂等、禁止静默回退、文档与计划优先、隔离）以单一权威文本集中维护，其他仓库通过链接引用而非复制。附带 SKILL.md 格式的 agent 工作流、浅层启发式检查脚本 policy-scan（用于扫描其他代码库的疑似违规、供人工复核）、可选的 git pre-commit 钩子，以及通过 source-sha 头与英文原文同步校验的韩文翻译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八条固定不变量的单一权威文本（SSoT、幂等、隔离等）
- policy-scan.mjs 对其他代码库做启发式违规扫描
- 韩文翻译通过 source-sha 头与原文版本绑定并由 pre-commit 钩子校验
- SKILL.md 提供遵循该 README 的 agent 工作流

## 适用场景

- 让 AI agent 在编码工作流中遵循一套统一的工程不变量
- 对现有代码库扫描疑似违反不变量的模式供评审参考
- 在多仓库组织中以链接方式共享同一份工程规范

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: ## The Eight Invariants
> L47: `kuma-core-invariants` is a small canonical policy repo for AI-assisted engineering: the invariant text lives in on
> L53: - `SKILL.md`: agent workflow that defers to `README.md`

## 星数曲线

```mermaid
xychart-beta
    title "aldegad/kuma-core-invariants 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-16", "2026-12-19"]
    y-axis "stars" 42 --> 45
    line [43, 44, 43, 43]
```

2026-11-20 43 → 2026-12-19 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fb8a22cda789` · [字段定义](../../DATASET.md)*
