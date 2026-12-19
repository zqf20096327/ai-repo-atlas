# xcota/pos

⭐ 25 · Python · AGPL-3.0 · 推送 2026-11-14 · [GitHub](https://github.com/xcota/pos) · 个人维护 · 中文 README

**给 Claude Code 加持久记忆的本地 Markdown 文件夹，记住用户与决策**

一个下载解压即用的文件夹：在 Claude Code 会话中运行 /start 后，助手把用户身份、项目进展、决策和对话偏好写入本地磁盘的 Markdown 文件，并在每次对话开始时重新读取，从而跨会话保持记忆。数据全部存于用户自有磁盘，无账号无服务器；可选安装语义检索（约 1.3GB 辅助文件），拒绝则退化为精确词匹配。三个斜杠命令 /session-save、/recall、/reflect，整理记忆需用户确认。需要 Mac 或 Linux、付费 Claude 计划、Python 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆以普通 Markdown 文件存于用户磁盘，可复制/删除/编辑
- 每次对话开始自动读取记忆，提供 /session-save、/recall、/reflect 三命令
- 可选语义检索（安装前询问磁盘占用），无则按精确词搜索
- 记忆整理与遗漏回顾仅在用户确认后执行

## 适用场景

- 不想每次对话都重新介绍自己和项目背景
- 中断数月后回到任务，询问上次进展到哪
- 把对话中的约定和偏好（如称呼、行文风格）固化下来长期生效

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: **A folder on your computer where an AI assistant remembers you: what you are doing, what you decided, and how you 
> L18: **Who this is for.** Anyone who has heard of ChatGPT and wants more from AI than one-off answers. You do not need t
> L32: - **The Claude Code program and a paid Claude plan** (Pro or Max, from Anthropic). Claude Code is a program made by

## 星数曲线

```mermaid
xychart-beta
    title "xcota/pos 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-12", "2026-12-19"]
    y-axis "stars" 24 --> 29
    line [28, 26, 25, 25]
```

2026-11-20 28 → 2026-12-19 25（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `663a0c6c2777` · [字段定义](../../DATASET.md)*
