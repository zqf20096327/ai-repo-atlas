# atrislabs/atris

⭐ 74 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/atrislabs/atris) · [官网](https://atris.ai) · 组织维护

**给 coding agent 团队提供共享记忆与任务工作区的 CLI**

atris 是一个 CLI 工具：在仓库中创建 atris/ 文件夹（MAP.md、TODO.md、日志、wiki、任务清单），供 Claude Code、Codex、Cursor 等编码 agent 在每次会话前读取，实现跨会话、跨 agent 的项目记忆共享。围绕任务卡流转（new/accept/revise）组织 agent 工作，run/autopilot 命令驱动编码工具自主执行并附验证检查，高风险操作等待人工确认。部分云功能（站点发布、集成）需 atris login 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- atris/ 文件夹作为跨会话共享记忆：地图、任务、日志、wiki，均以纯文件形式经 git 审查
- atris init 生成 CLAUDE.md、AGENTS.md、.claude/、.cursor/ 等供各 agent 读取
- task 工作流带验证命令（--verify）与人工 accept 环节
- autopilot/member run 驱动多 agent 并行执行任务

## 适用场景

- 让 Claude Code/Codex/Cursor 在同一项目里接续彼此的工作进度
- 用带验证检查的任务卡管理 agent 完成的编码工作
- 多 agent 团队共享一份项目记忆与每日日志

## 场景标签

`Agent 记忆` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: It adds an `atris/` folder to your repo that every coding agent reads before it works: a map of the code, a task lis
> L138: Atris gives Claude Code, Codex, Cursor and any other agent a memory that lasts across sessions. The memory is plai

## 星数曲线

```mermaid
xychart-beta
    title "atrislabs/atris 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-30", "2026-12-31"]
    y-axis "stars" 70 --> 75
    line [71, 72, 74, 74]
```

2026-12-02 71 → 2026-12-31 74（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `565bc04390ba` · [字段定义](../../DATASET.md)*
