# AltimateAI/claude-consensus

⭐ 35 · MIT · 推送 2026-12-17 · [GitHub](https://github.com/AltimateAI/claude-consensus) · [官网](https://altimate.ai/) · 组织维护

**为 Claude Code/Codex 用户提供多模型共识代码评审插件**

Claude Code 与 Codex 的插件，让多个 AI 模型独立评审代码、实施方案、文档或技术提案，再经结构化综合与批准轮次收敛到共识。宿主模型担任主评审（Claude Code 中由 Claude 主导，Codex 中由 Codex 主导），外部评审团通过 pi CLI/OpenRouter 或原生 CLI 接入，支持可配置法定人数、不可用模型跳过、会话工件留存于 /tmp 供调试审计。最小配置为宿主加 1 个外部模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型独立评审后经结构化综合与批准轮次收敛共识
- 宿主模型担任主评审，Codex 排除自身于外部评审团
- 可配置 quorum 与优雅降级（不可用模型自动跳过）
- 同一提示词下各模型独立评审，无交叉污染

## 适用场景

- 提交前让多个模型对暂存代码改动做共识评审
- 实施方案落地前收集多模型意见
- 对架构文档或技术提案做多模型评审

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Multiple AI models independently review code, implementation plans, documents, or technical proposals, then converge
> L73: |Model|Provider|OpenRouter ID|Claude native|Codex external|
> L130: - **Quorum**: configurable per host.

## 星数曲线

```mermaid
xychart-beta
    title "AltimateAI/claude-consensus 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-20 34 → 2026-12-19 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ed8fc046aaf5` · [字段定义](../../DATASET.md)*
