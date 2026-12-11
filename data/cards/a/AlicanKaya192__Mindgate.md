# AlicanKaya192/Mindgate

⭐ 3 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/AlicanKaya192/Mindgate) · [官网](https://alican-kaya.com/) · 个人维护

**为 Claude Code 提供护栏与 AI 维护的 Obsidian 第二大脑**

将 Claude Code 与 Obsidian Markdown 笔记库组合为第二大脑：模型在工作中记录想法、决策、问题与进度，后续会话读回。安全机制为核心——Python 脚本以 Claude Code hooks 形式在命令执行、文件写入、网页访问前拦截危险操作（command_guard/write_guard/site_guard 等 13 个 hook）。附带 43 个技能、13 个 agent、46 条规则与 claude.ai 仪表盘。要求 Windows 11、Python 3.10+、git 与 Claude Code；Antigravity/Gemini CLI/Codex CLI 为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python hooks 在执行前拦截危险命令、受保护文件写入与未批准网站
- 43 个技能与 13 个 agent 配合 46 条编号规则的 vault 结构
- 安装器逐步询问、支持 dry-run、不覆盖已有文件
- 实验性支持 Antigravity、Gemini CLI 与 Codex CLI

## 适用场景

- 让 Claude Code 长期记住项目决策与进度
- 限制编码助手在电脑上的危险操作
- 用 Obsidian 图谱与链接管理 AI 维护的笔记

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L22:  A second brain for AI coding assistants, and the guards that decide what they may do on your computer.
> L39: Mindgate turns Claude Code and an Obsidian folder of Markdown notes into a second brain: Claude keeps the notes, re
> L55: Claude Code gets 13 agents, 43 skills and a global instruction file that points it to the vault. The rules file has

## 星数曲线

```mermaid
xychart-beta
    title "AlicanKaya192/Mindgate 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `3c35ea0f360f` · [字段定义](../../DATASET.md)*
