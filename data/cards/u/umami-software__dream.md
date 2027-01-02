# umami-software/dream

⭐ 55 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/umami-software/dream) · [官网](https://dream.umami.is) · 组织维护

**将多款 AI agent CLI 汇入统一桌面工作区的应用**

Dream 是一款桌面应用，把终端中的 AI agent CLI（Codex、Claude Code、OpenCode、Grok Build、Google Antigravity）整合进统一界面，提供 Chat、Bots、Imagine、Code 四个视图：分别对应独立文件夹的对话、可复用的自定义机器人、图像生成集合，以及支持 Git worktree 分支、diff 审查与拉取请求的代码视图。本地 Dream Host 后台存储项目与历史并在桌面关闭后继续运行，可跨设备配对或经 Hub API/MCP 提供独立 Host。提供 macOS/Windows/Linux 安装包，开发需 Node.js 24 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一界面接入 5 种 agent CLI，并在独立 Git worktree 中并行运行
- 四种视图：Chat、Bots、Imagine（图像生成集合）、Code（含 diff 审查与 PR）
- 本地 Dream Host 在桌面关闭后继续运行 agent，支持跨设备配对
- 支持 skills、保存的提示词与 MCP 服务器管理

## 适用场景

- 在多个 agent 之间切换并排运行编码任务并审查改动
- 把常用任务保存为带固定模型与指令的 Bot
- 在多个设备上继续同一对话或跟踪运行中的 agent

## 场景标签

`编码 Agent` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Dream brings the AI agents you use in your
> L18: 1. Install and sign in to at least one agent CLI on your computer. Dream
> L52: Dream starts a local Host automatically. It stores your projects and chat

## 星数曲线

```mermaid
xychart-beta
    title "umami-software/dream 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 50 --> 56
    line [51, 55, 55]
```

2026-12-30 51 → 2027-01-02 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7b7ba37655df` · [字段定义](../../DATASET.md)*
