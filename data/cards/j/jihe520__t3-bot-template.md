# jihe520/t3-bot-template

⭐ 7 · JavaScript · 推送 2026-12-07 · [GitHub](https://github.com/jihe520/t3-bot-template) · 个人维护 · 中文 README

**把 T3 Code 项目变成带灵魂与记忆的本地个人 bot 模板**

一个将 T3 Code 项目转换为本地个人 bot 的模板：bot 拥有 SOUL.md/MEMORY.md 构成的身份与记忆，通过 delegate_task 把代码工作委托给 worktree，并按定时任务每晚执行记忆整理（dream）。记忆变更须走 CLI 校验并 git 提交，dream 操作受四类操作与配额限制，Claude Code hooks 层强制只读守护。依赖 T3 Code（0.1.14）、Node 18+ 与 git；内部规则与提示文件为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SOUL.md/MEMORY.md 承载身份与热记忆，session 启动时重读以注入变更
- 记忆变更强制走 CLI：拒绝多行/过长/疑似密钥/重复条目，git 提交可回滚
- dream 整理受四类操作约束：[keep] 行不可动、单次删除上限 25%、add 须引用原文
- Claude Code hooks 实现只读 look-around 与 dream 会话权限控制

## 适用场景

- 为自己搭建一个有持久记忆与固定人格的本地聊天 bot
- 用定时任务和 webhook 让 bot 每晚自动整理记忆
- 让 bot 委派代码任务并回传结论链接，自己不读代码

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L7: Turn a T3 Code project into your own local bot. One folder is one bot: it has its own identity and memory, hands cod
> L24: The agent asks you a few questions (name, job, tone, the Never list, dream time) and does the rest. You need T3 Cod
> L29: - **Remember**: say "remember …" and it saves a line with `node bot/cli.mjs remember`. Rules you set yourself are t

## 星数曲线

```mermaid
xychart-beta
    title "jihe520/t3-bot-template 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-23", "2026-12-26"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-10 5 → 2026-12-26 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d5cee0ce33d9` · [字段定义](../../DATASET.md)*
