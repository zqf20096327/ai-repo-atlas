# CYH0415/muse-tuning-guide

⭐ 23 · MIT · 推送 2026-12-17 · [GitHub](https://github.com/CYH0415/muse-tuning-guide) · 个人维护 · 中文 README

**帮助 Meta Muse 用户诊断修复记忆膨胀与规则冲突的指南**

面向 Meta Muse 长期使用中出现的记忆膨胀、规则冲突、上下文爆炸与安全拒答泄漏问题，提供技术文档、脱敏配置模板与诊断技能。仓库不含脚本，仅含架构参考文档、标准操作流程（SOP）、常驻文件模板和可移植的 SKILL.md 定义；核心机制包括症状-修复索引、上游生产者先清理原则、派生文件禁止手编以及上下文/会话生命周期管理。提供英文与中文双语版本。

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

- 症状到修复的索引表，映射 5 类常见故障的根因与参考文档
- 两个双语 SKILL.md：muse-self-check 自审计与 muse-doctor 只读诊断
- 五条核心原则：职责分离、先上游后下游、禁止手编派生文件、上下文管理、模型边界

## 适用场景

- MEMORY.md 反复堆积日志需要系统性清理
- 上下文与 token 用量异常膨胀时定位根因
- 一次安全拒答污染后续任务后的修复

## 场景标签

`Agent 记忆` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Technical documentation, desensitized configuration templates, and diagnostic skills for **Meta Muse** users to diag
> L7: This repository contains **no scripts**—only architectural reference docs, standard operating procedures (SOPs), sta

## 星数曲线

```mermaid
xychart-beta
    title "CYH0415/muse-tuning-guide 星数(近 11 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 24
    line [5, 6, 11, 12, 13, 15, 16, 20, 22, 23, 23]
```

2026-12-20 5 → 2027-01-02 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `feb9596fd385` · [字段定义](../../DATASET.md)*
