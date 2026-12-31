# LARi-UQAC/ResearchTools

⭐ 17 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/LARi-UQAC/ResearchTools) · [官网](https://lari-uqac.github.io/ResearchTools/) · 组织维护

**面向研究者与研究生的工作审计 AI 工具箱**

为研究者-教授与研究生构建的 AI 辅助工具箱：文献综述、论文与学位论文审计、BibTeX 清理、审稿回复、投稿包；代码/PCB/3D CAD 设计审查；以及由本地模型承担重度生成的开发循环。结构上由命令驱动 agent、agent 调用技能（33 个），配 Obsidian vault 与 graphify 代码图两种记忆，通过 rt-observe 仪表盘监视会话。核心形态是以 `.claude/` 为单一来源、镜像到 Claude Code/Copilot/OpenCode/Continue/Aider/Codex 等多个 harness 的技能集；README 明确声明不得用其替代人工判断或做正式评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 个技能覆盖论文审计、引用核验、pdf2md 转换、工程标准检索等
- local-writer/local-coder 将生成任务推到本地模型以节省云端 token
- 双记忆架构：Obsidian vault + graphify 代码图，仅经由 local-writer agent 访问
- 以 .claude/ 为规范源镜像到 6+ 个 harness（Claude Code、Copilot、OpenCode、Continue、Aider、Codex）

## 适用场景

- 在审稿人或答辩委员会之前对论文/学位论文做自查审计
- 用本地模型离线批改本科实验报告 PDF
- 按 ScholarEval 量表对稿件打分并核验引用是否与原文贡献一致
- 管理本地 LLM 的上下文窗口与显存适配（opt-local-vram-llm）

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L23: ResearchTools is an AI-assisted toolbox for researcher-professors and graduate students. It finds and fixes what's 
> L45: |Catch a missing reference or a broken hypothesis flow after the reviewer does|An auditor scores the manuscript fir
> L51: |Grade undergraduate lab reports without sending them to a cloud model|`/work-ugs-audit` grades a folder of PDF rep

## 星数曲线

```mermaid
xychart-beta
    title "LARi-UQAC/ResearchTools 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-22", "2026-12-31"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-01 15 → 2026-12-31 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0af4250e6eb5` · [字段定义](../../DATASET.md)*
