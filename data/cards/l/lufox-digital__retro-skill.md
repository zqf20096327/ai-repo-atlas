# lufox-digital/retro-skill

⭐ 37 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/lufox-digital/retro-skill) · 组织维护

**给 AI 编码 agent 做会话复盘的 Claude Code 技能**

以 Claude Code 插件形式运行的会话复盘工具，通过 /retro 命令读取会话 transcript，识别摩擦点、未达成目标与可复用经验，并将每条发现路由到七个目的地（全局规则、项目规则、技能 PR、checkpoint、harness 产物等）。先跑 22 项确定性信号的机械预筛，再由 LLM 分类；每次变更前校验既有授权，未覆盖的决策交由人工确认。依赖 Claude Code、uv（Python 3.11+）、jq、git 等工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种模式：Sweep/Spotlight/Outcome/Audit/Promote/Done
- 22 项确定性信号的机械预筛层，降低 token 成本
- 按权威归属将学习路由到七个目的地
- 机制式预筛与 LLM 分类结合，人工审批落地变更

## 适用场景

- 复盘一次 Claude Code 编码会话中的摩擦与教训
- 把会话中学到的规则沉淀到 AGENTS.md/CLAUDE.md
- 定期审计跨会话的设计漂移与约定侵蚀

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session
> L125: The pipeline is built in layers (the project calls them *Schicht* A/B/C/D — layer A/B/C/D). The deterministic laye

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2027-01-01"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-12-05 33 → 2027-01-01 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `48412d99e5a6` · [字段定义](../../DATASET.md)*
