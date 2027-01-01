# rounakagrawal7/GridSetup

⭐ 10 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/rounakagrawal7/GridSetup) · 个人维护

**本地优先的个人 AI agent：持久记忆与 95+ 工具的四端运行时**

GRID 是面向单人操作者的本地优先 AI agent：一个 Python host 持有运行时、DuckDB 状态与工具策略，四个客户端（TUI、Compose Desktop、Android、Web 命令甲板）附加到同一 host。支持本地模型（Ollama/LM Studio）或云模型（BYOK），提供分层记忆与治理、人工审批的 DNA 技能演化流水线、97/98 个工具的现场工具箱（OSINT、计算机视觉、本地视频编辑、会议纪要、Pilot Mode 审批等）、15 个聊天通道与远程 SSH/Docker 机器管理。提供 Windows 安装包与源码运行，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层记忆治理：置信度评分用户模型、FTS5 转录检索、每 5 轮蒸馏、记忆微调与去重合并
- 人工审批的 DNA 技能演化：GRID 与 OpenCode 测试、diff、提案，未经决策不采纳
- 默认检出 98 个运行时工具（95 核心 + 3 个 Python 技能工具），覆盖 OSINT/SDR/视觉/自动化等 16 组
- Approval-first Pilot Mode：dry-run、逐动作人工审批、3 秒取消倒计时、PII 脱敏与审计

## 适用场景

- 在本机运行一个跨会话记住我的个人 agent 并通过手机/桌面/终端接入
- 会议音频转纪要：摘要、决策、行动项与 FTS5 检索
- 通过审批制 Pilot 模式让 agent 代为执行自动化操作
- 管理远程 SSH/Docker 机器与技能目录运维

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local-first AI agent with persistent Life, layered memory, human-approved skill evolution, a field reconnaissanc
> L33: **GRID is a local-first AI agent for one operator.** It runs on your machine, talks to a local model (Ollama, LM St
> L47: - **Local-first for one operator** — a single Python host owns the runtime, DuckDB state, tool policy and audit log

## 星数曲线

```mermaid
xychart-beta
    title "rounakagrawal7/GridSetup 星数(近 2 点)"
    x-axis ["2026-10-18", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-10-18 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `29c7cfbb44cf` · [字段定义](../../DATASET.md)*
