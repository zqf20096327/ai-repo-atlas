# HidekiAI/llm-lessons

⭐ 3 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/HidekiAI/llm-lessons) · 个人维护

**给编码 agent 提供跨会话经验教训记忆的本地 CLI**

一个 Rust 编写的本地 CLI（lessons），把每次调试中遇到的问题、根因、修复方法与失败尝试记录进本地 SQLite 数据库，供人或 LLM 在下次调试前检索，避免 agent 跨会话重复犯错。支持 work/personal/shared 三个分离的数据库文件以隔离数据，通过自有 git 仓库在多机间同步；既可通过安装到 agent 的 skill 与 prompt hook 接入，也可选配 MCP server（search_lessons/record_lesson 两个工具）供无 shell 工具的 agent 使用，不依赖具体模型或供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录问题、根因、修复与失败尝试，供检索以避免重复踩坑
- work/personal/shared 三个独立数据库文件实现数据隔离，经自有 git 仓库多机同步
- 提供 skill 安装、opencode prompt hook 插件与可选 MCP server 三种接入方式
- --always-required 标记常设规则，bypassed 计数统计 agent 被重复提醒的次数

## 适用场景

- 让编码 agent 在动手调试前先检索历史教训，避免重复同一错误
- 在多台机器（如工作与家用电脑）间同步积累的经验教训
- 隔离记录工作与个人项目的调试数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: Your coding assistant fixed a similar pattern of bugs last week. Today it walks straight into it again: the rules yo
> L12: `lessons` is a small CLI that records each problem: what went wrong, why, what fixed it, and what was tried that di
> L103: Agents use the `lessons` CLI by default: the shipped skill runs `lessons search --by-reminders` and `lessons add`,

## 星数曲线

```mermaid
xychart-beta
    title "HidekiAI/llm-lessons 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f876ae44aaf1` · [字段定义](../../DATASET.md)*
