# OoneBreath/project-brain

⭐ 15 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/OoneBreath/project-brain) · [官网](https://fixflex.co.uk/project-brain.html) · 个人维护

**为 AI 编码代理提供跨会话持久化项目记忆的技能**

以 Claude Code 技能形式安装的纯 Markdown 记忆约定：在工作区维护 .project-brain/ 目录，包含手写 index.md 地图与生成的紧凑索引，代理按索引逐级加载主题细节。支持三级加载（全局地图/项目索引/主题文件）、HOT-WARM-COLD 分层、决策日志与到期复核、版本化保留被替换方案、human/ai-inferred 来源标注。零运行时依赖（仅 Python 3 标准库），适用于 Claude Code、Codex、Cursor、Windsurf 等可读文件的代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级索引按需加载，会话启动地图上限 9,000 字符
- 决策日志支持 expect/check 到期复核，从实际数据关闭条目
- HOT/WARM/COLD 分层使 token 成本随记忆增长保持有界
- 零运行时依赖，纯 Python 3 标准库生成索引

## 适用场景

- 每次新会话不用重复向 AI 解释项目架构与历史
- 跨多个项目工作时代理不混淆各项目的栈与决策
- 数月后回到项目时代理仍能恢复上下文并继续未完成工作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Project Brain is a skill that gives your AI agent a small, navigable **map** of your projects — their stack,
> L11: It is **not** a database, a server, or another AI wrapper. It's a convention plus a skill: a
> L14: tools — **Claude Code · Codex · Cursor · Windsurf**, or any file-reading agent.

## 星数曲线

```mermaid
xychart-beta
    title "OoneBreath/project-brain 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `586743bcdfad` · [字段定义](../../DATASET.md)*
