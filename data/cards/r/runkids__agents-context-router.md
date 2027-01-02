# runkids/agents-context-router

⭐ 11 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/runkids/agents-context-router) · 个人维护

**给编码 agent 瘦身 AGENTS.md：按任务路由专属文档**

一个面向编码 agent 的 skill：把冗长的项目说明拆成精简的 AGENTS.md 任务表与按需加载的 topics 文档，由本地 Python 脚本（标准库实现）输出选中的文件或 Markdown 段落，并检查空 topic、缺失文件、标题歧义、孤儿页面等问题，默认限制共享文件 8 KiB、单 topic 16 KiB。目标用户是使用 Claude Code、Codex 等编码 agent 且项目说明文件过大的开发者。提供 Claude Code、Codex、OpenCode 等十余种客户端的插件安装方式；DeepSeek Harness 通道标注为预发布版本且未验证会话内技能发现。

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

- AGENTS.md 保留共享规则，任务专属指令按需以 topic 加载
- 本地 Python 脚本（3.8+ 标准库）实现 list/--find/check 命令
- check 检查空 topic、标题歧义、孤儿页面并施加字节预算（8 KiB/16 KiB）
- 提供 Claude Code/Codex/OpenCode/Pi 等多种客户端安装通道

## 适用场景

- 项目说明文件过长，agent 在不相关任务上也加载大量上下文
- worker 报错时只读取对应调试文档，跳过部署指南与历史记录
- 迁移或重构 AGENTS.md 前后对比 token 消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **agents-context-router** is a skill for coding agents. It turns lengthy project instructions into a short task tabl
> L9: The agent chooses a topic from the table. A local Python script prints the selected files or Markdown sections. When
> L33: The skill checks what each client loads, flags conflicting rules, preserves Claude-specific instructions and keeps 

## 星数曲线

```mermaid
xychart-beta
    title "runkids/agents-context-router 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-10-28", "2026-11-06", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [4, 3, 4, 10, 10]
```

2026-10-18 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f6b4088876a7` · [字段定义](../../DATASET.md)*
