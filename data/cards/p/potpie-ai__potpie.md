# potpie-ai/potpie

⭐ 5,823 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/potpie-ai/potpie) · [官网](https://potpie.ai) · 组织维护

**为编码 Agent 提供本地项目上下文图的 CLI**

Potpie 是一个本地 CLI，为每个项目存储上下文图（context graph），把代码与其背后的决策、历史修复、负责人和约定链接起来，每条事实保留来源引用。工作流：运行 setup 选择编码 Agent（claude/codex/cursor/opencode），自动下载嵌入模型、启动守护进程、注册仓库并安装对应 skills；Agent 在任务前读取图、任务后记录所学。架构为两个原生程序（无需 Python），图存储在 ~/.potpie 下的 LMDB，本地使用无需账号，可通过托管主机共享图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地上下文图：代码关联决策、修复历史、负责人与约定，每条事实带来源引用
- 一条 setup 命令为 Claude Code/Codex/Cursor/OpenCode 安装 skills 并启动本地守护进程
- graph explorer UI 浏览项目实体与链接，支持图快照导入导出
- 集成 GitHub/Linear/Jira/Confluence 作为 Agent 可读的事实来源

## 适用场景

- 让编码 Agent 在动手前了解仓库的历史决策与约定
- 团队共享项目知识图供多个 Agent 与成员读取
- 记录并检索开发过程中的决定与修复经验

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L11: Potpie is a CLI that stores a context graph for each project on your machine. The graph links code to the decisions
> L37: Setup creates the Potpie home directory (`~/.potpie`), downloads the embedding model, and starts the daemon. It the
> L107: People and coding agents use the same `potpie` commands. The CLI sends graph reads and writes to the local daemon 

## 星数曲线

```mermaid
xychart-beta
    title "potpie-ai/potpie 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 5804 --> 5824
    line [5805, 5806, 5809, 5810, 5811, 5812, 5816, 5815, 5814, 5816, 5817, 5818, 5820, 5821, 5822, 5823, 5823]
```

2026-12-01 5,805 → 2026-12-30 5,823（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2615e0f09c1b` · [字段定义](../../DATASET.md)*
