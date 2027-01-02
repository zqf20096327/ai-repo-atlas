# lufox-digital/retro-skill

⭐ 37 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/lufox-digital/retro-skill) · 组织维护

**为 AI 编码 agent 做会话复盘的 /retro 技能：沉淀经验到合适文件**

以 Claude Code 插件形式发布的会话复盘技能，也在 Codex 中运行、经 transcript 适配器读取 opencode 会话。/retro 分析当前会话转录，检测摩擦、未达成目标与可复用经验；先跑确定性机械预扫描（22 种信号）降 token 成本，LLM 作主分类器，将每条发现裁决为提案或处置，并路由到七个目的地（个人规则、项目规则、技能 PR、checkpoint、harness 产物等）。要求 uv、jq、git 等工具，改动前检查既有授权、未覆盖决策需人工确认。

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

- 六种模式：Sweep 全会话扫描、Spotlight 聚焦单问题、Outcome 事后回放、Audit 跨会话审计、Promote 记忆归位、Done 完成门
- 机械预扫描 22 种确定性信号，LLM 负责主分类
- 按'谁拥有真相'将学习路由到七个目的地，而非堆入单个指令文件
- 提案须有授权才执行，未覆盖决策交人工确认

## 适用场景

- agent 编码会话结束后复盘摩擦点并沉淀为规则或技能更新
- 定期审计跨会话的设计漂移与约定侵蚀
- 本地记忆/规则文件堆积后重新归位到规范归属

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2027-01-02"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-12-05 33 → 2027-01-02 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0a829dd32a34` · [字段定义](../../DATASET.md)*
