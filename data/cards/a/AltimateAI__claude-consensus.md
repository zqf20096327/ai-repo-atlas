# AltimateAI/claude-consensus

⭐ 35 · MIT · 推送 2026-11-02 · [GitHub](https://github.com/AltimateAI/claude-consensus) · [官网](https://altimate.ai/) · 组织维护

**为 Claude Code/Codex 提供多模型共识代码与方案评审的插件**

以插件形式嵌入 Claude Code 与 Codex：多个模型从同一 prompt 独立评审代码、实现方案或文档，再经结构化综合与批准轮达成共识，宿主模型担任首席评审（Claude Code 中由 Claude 主导，Codex 中由 Codex 主导）。评审面板可配置，支持通过 pi CLI/OpenRouter 或原生 CLI 调用外部模型，提供 quorum 配置、不可用模型跳过的降级机制，评审产物存于 /tmp 供调试审计。需宿主环境 Claude Code 或 Codex 方可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型独立评审 + 结构化综合与批准轮的共识机制
- 宿主模型担任首席评审（Claude/Codex 各自主导）
- 可配置 quorum 与不可用模型跳过的优雅降级
- 配置可替换面板槽位或新增 OpenRouter 模型

## 适用场景

- 提交前对 staged changes 做多模型代码评审
- 对实现方案（如缓存设计）做多模型评审
- 对架构文档或技术提案做多模型共识审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Multiple AI models independently review code, implementation plans, documents, or technical proposals, then converge
> L63: |Claude Code or Codex|Yes|The host environment determines the lead reviewer|
> L73: |Model|Provider|OpenRouter ID|Claude native|Codex external|

## 星数曲线

```mermaid
xychart-beta
    title "AltimateAI/claude-consensus 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-21", "2026-12-08"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-08 33 → 2026-12-08 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a1732a4f21b7` · [字段定义](../../DATASET.md)*
