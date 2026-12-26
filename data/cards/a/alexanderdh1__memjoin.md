# alexanderdh1/memjoin

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/alexanderdh1/memjoin) · [官网](https://github.com/alexanderdh1/memjoin/blob/main/docs/writeup.md) · 个人维护

**为 Claude Code 提供单人长期记忆的 MCP 服务器与 hooks 集合**

memjoin 通过 Claude Code hooks 与 MCP 服务器，在本地单个 SQLite 文件（含 FTS5）中记录用户偏好、知识背景、学习方式与任务耗时，并以会话起始卡片（上限 1,500 tokens）和 recall 查找（默认返回最多 400 tokens）注入上下文。记录采用追加式修正（end/correct/retract），删除仅限用户命令。由固定 Python 规则将 Claude 报告转为状态。作者声明为单人日常使用的个人项目，仅在 Windows 11 实测，macOS 与多机共享未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- hooks + MCP server 架构，数据存于本地 SQLite（FTS5）文件
- 追加式记忆：记录只被结束/修正/撤回，来源可追溯，用户可一键删除
- lookup 与 push 两种上下文交付方式，附各模型的检索评测结果
- 任务耗时估计校正可学习，可在 config.toml 中关闭

## 适用场景

- 让跨多个项目的 Claude Code 记住我的偏好与知识背景
- 校正 Claude 给出的任务耗时估计
- 用 memjoin forget 彻底删除某条记忆记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: A long-term memory for Claude Code about one person: you. It remembers facts with their history, what you know and h
> L11: **Who it's for:** someone who uses Claude Code every day, across several projects, and wants it to remember them: h

## 星数曲线

```mermaid
xychart-beta
    title "alexanderdh1/memjoin 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5a7196df2adc` · [字段定义](../../DATASET.md)*
