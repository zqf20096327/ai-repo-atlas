# atrislabs/atris

⭐ 72 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/atrislabs/atris) · [官网](https://atris.ai) · 组织维护

**为编码 agent 提供跨会话项目记忆与工作区管理的 CLI**

atris 将任意代码仓库转化为 agent 可操作的工作区：以仓库内纯文本文件（MAP.md、wiki/、logs/）实现跨会话共享记忆，多个 agent 与人读取同一份文件并经 git 审查。提供 plan→do→review 循环、任务跟踪与验证机制，agent 完成的任务必须通过命令检查并由另一引擎复核。以 npm 全局 CLI 安装，需 Node.js 18+，`atris task` 需 Node.js 22+；云端工作区、自着陆合并等功能需额外设置或显式开启。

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

- 仓库内纯文本共享记忆：MAP.md 索引、wiki 页面、每日日志
- plan→do→review 循环，任务须附带可执行验证命令
- 第二引擎复核机制：审查引擎从不与执行引擎相同
- 连续失败三次的任务自动停止并等待人工介入

## 适用场景

- 让多个编码 agent 在同一仓库共享上下文协作
- 追踪 AI 在项目里实际改动了什么并要求证明
- 让 agent 自主领取带测试的修复任务并持续工作

## 场景标签

`Agent 记忆` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Under the hood it is an operating system for AI work. It turns any repo into a workspace an agent can actually opera
> L19: Atris gives Claude Code, Codex, Cursor and any other agent a memory that lasts across sessions. The memory is plain
> L60: - A strict `plan -> do -> review` loop

## 星数曲线

```mermaid
xychart-beta
    title "atrislabs/atris 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-26 71 → 2026-12-25 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5a266e1563bc` · [字段定义](../../DATASET.md)*
