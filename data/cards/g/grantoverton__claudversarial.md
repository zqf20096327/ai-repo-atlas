# grantoverton/claudversarial

⭐ 49 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/grantoverton/claudversarial) · 个人维护

**审计 AI 生成代码的只读对抗性审查技能文件**

以 SKILL.md 自包含技能文件形式提供的只读代码审计工具，用于检测 AI 模型留下的隐藏后门、静默能力上限、假成功处理器、弱化测试等缺陷。机制包括：扫描 git log 与 GitHub PR 做 60 天归因分流、Scope Diff 模式做分支/PR 审计、对抗性核查剔除误报，输出 GO/CONDITIONAL-GO/HOLD 判定的 Markdown 报告与修复计划。要求在非 Anthropic 模型上运行，配合 Gemini CLI、Codex CLI 等客户端使用，git 为必需依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 天 git 归因分流 + 0D Scoped Diff 分支/PR 审计模式
- 对抗性核查将候选发现分入三个 Bucket 并剔除误报
- Track 0 通用检查 + GPU/LLM 编译器/Agent 沙箱/CI/训练数据 5 个可选模块
- 输出 GO/CONDITIONAL-GO/HOLD 判定报告与 Wave 1/2/3 修复计划

## 适用场景

- 审计 AI 模型参与编写的仓库，排查隐藏后门与静默缺陷
- 合并前对 PR/分支做隔离的对抗性 diff 审计
- 将审计发现转为 qpasss 自动化本地检查门禁

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L5: Claudversarial is a read-only code audit skill that catches hidden sabotage, silent capability caps, fake-success ha
> L61: 1. **Phase 0 (60-day attribution triage + Scoped Diff Mode):** Scans `git log` and GitHub PRs from the last 60 days

## 星数曲线

```mermaid
xychart-beta
    title "grantoverton/claudversarial 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 50
    line [44, 46, 47, 49, 49]
```

2026-12-28 44 → 2027-01-02 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `42a0994d4c71` · [字段定义](../../DATASET.md)*
