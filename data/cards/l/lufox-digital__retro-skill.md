# lufox-digital/retro-skill

⭐ 37 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/netresearch/retro-skill) · 组织维护

**AI 编程 agent 会话复盘技能：检出摩擦并沉淀为规则/技能**

以 Claude Code 插件形式发布的 /retro 技能，读取 agent 会话转录，先执行 22 个确定性信号的机械预扫描，再由 LLM 做主分类，将摩擦、未达目标与可复用经验裁决为提案，按"谁拥有真相"原则路由到七个目的地（全局/项目规则文件、技能 PR、checkpoint、harness 产物等）。提供 Sweep/Spotlight/Outcome/Audit/Promote/Done 六种模式。要求宿主 Claude Code 及 uv、Python 3.11+、jq、git 等工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机械预扫描 22 个确定性信号（A1–A22）+ LLM 作为主分类器的分层管线
- 七类目的地路由：个人/项目规则、技能 PR、checkpoint、harness 产物等
- 六种模式：Sweep/Spotlight/Outcome/Audit/Promote/Done
- 无微调的持续学习：将转录转化为 agent harness 文本变更

## 适用场景

- agent 编程会话结束后复盘摩擦并沉淀为规则或技能
- 跨会话审计架构漂移与约定侵蚀
- 清理堆积的本地记忆并归位到权威文件

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37]
```

2026-12-05 33 → 2026-12-21 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d116d4a11831` · [字段定义](../../DATASET.md)*
