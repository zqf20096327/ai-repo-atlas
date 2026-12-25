# phreakocious/symbion

⭐ 11 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/phreakocious/symbion) · [官网](https://symbion.nullphase.net/) · 个人维护

**与编码 agent 共享的工单队列与项目笔记库**

以 JSONL 条目存于项目旁的 git 仓库，记录 bug、任务、决策与已验证结果；session-start hook 让 agent 会话开始时读取未解决条目，/symbion:wrap 在会话结束时生成交接提交。条目可挂在 commit、文件或项目上，gotcha 条目在 agent 首次读写该文件时触发。CLI 不依赖任何 agent 可单独使用，另提供本地网页视图与看板。不运行模型、无服务器、无 API key。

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

- 会话启动 hook 自动交付未解决条目，会话结束以 store commit 做交接
- 条目挂在 commit/文件上，gotcha 条目在 agent 触碰文件时出现
- 纯 JSONL + git 存储，无服务器、无账户、无数据库
- check 记录运行时的 commit，代码推进后显示 behind 状态

## 适用场景

- 让编码 agent 每次会话从上次停止处继续
- 跨会话记录 bug、任务与 agent 向用户提出的待答问题
- 按文件/测试建跨代码库的检查清单看板

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L18:  full : the open entries at session start, and a file's gotchas the first time the agent touches that file. The CLI
> L54: - **Plain files you own.** The entries are JSONL in a git repo beside the
> L140: - **Memory tools.** symbion runs no model: no API key, no embeddings, no cost

## 星数曲线

```mermaid
xychart-beta
    title "phreakocious/symbion 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-02 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `98bd5d83af90` · [字段定义](../../DATASET.md)*
