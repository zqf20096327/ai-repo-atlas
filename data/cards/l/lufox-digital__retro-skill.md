# lufox-digital/retro-skill

⭐ 37 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/netresearch/retro-skill) · 组织维护

**为 AI 编码 agent 提供 /retro 会话复盘的技能**

以 Claude Code 插件形式分发的会话复盘技能，也可在 Codex 中运行、经 transcript 适配器读取 opencode 会话。它读取会话 transcript，先执行确定性机械预扫（22 种信号）再用 LLM 分类摩擦点、未达成目标与可复用经验，将结论路由到七个目的地（全局规则、项目规则、技能 PR、checkpoint、harness 产物等），每项变更前检查既有授权，未覆盖的决定交由人工确认。依赖 uv、jq、git 及 gh/glab。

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

- 确定性机械预扫提取 22 种摩擦信号以降低 token 成本
- LLM 分类并决定每个候选：提案或一行处置，按目的地分组排序
- 七类目的地权威优先路由：先问谁拥有真相再决定存储位置
- 提供 Sweep/Spotlight/Outcome/Audit/Promote/Done 六种模式

## 适用场景

- 会话结束后复盘摩擦点并把经验落到规则或技能
- 按月回放历史会话的后续结果（revert/CI 失败）做成效审计
- 本地记忆堆积时盘点并归位到全局规则文件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session
> L43: |Claude Code|The host that runs the plugin and the `/retro` command|

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-24"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-12-05 33 → 2026-12-24 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5f26cc7b60ad` · [字段定义](../../DATASET.md)*
