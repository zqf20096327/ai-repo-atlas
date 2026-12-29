# Codara-Solutions/codara-studio

⭐ 98 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Codara-Solutions/codara-studio) · [官网](https://studio.codarasolutions.com) · 组织维护

**给开发者的 AI 编码代理桌面控制台：一窗监督多个 agent**

Electron 桌面应用，把 Claude Code、Codex、Grok、Pi 等本机已装的 agent CLI 并排运行，配套 Chat/Terminal 双视图、任务看板、变更评审、Git/GitHub、文件与 Jupyter 笔记本编辑、内置浏览器预览以及 SSH 远程工作区。关键机制：通过 MCP server 让 agent 调用浏览器与工具；`.codara/verify.json` 中的仓库检查通过后任务才进入 Done；任务可配独立 Git worktree 并行。限制：Windows 下 Chat 为只读，Linux 需自行从源码构建。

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

- 一窗并排运行六个 agent CLI（Claude Code/Codex/Grok/Pi 等），Chat 与 Terminal 同会话可切换
- 任务看板以 `.codara/verify.json` 中仓库检查通过为准才标记 Done
- 内置浏览器与 MCP server，agent 可打开页面、点击、截图并读取控制台
- 多账号管理、token 用量统计与定时/文件变更触发的 Automations

## 适用场景

- 在同一窗口监督多个编码 agent 并行处理不同任务
- 用看板给 agent 派活并以 CI 检查自动验收
- 通过浏览器预览给 agent 圈点网页元素反馈修改
- 用 SSH 工作区在远程机器上跑 agent 并用 tmux 保持会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: Studio runs the agent CLIs installed on your computer with the accounts you
> L130: Agents connected to Studio's MCP server can open pages,

## 星数曲线

```mermaid
xychart-beta
    title "Codara-Solutions/codara-studio 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 69 --> 100
    line [71, 84, 97, 96, 97, 98, 98]
```

2026-12-16 71 → 2026-12-29 98（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d625f6055190` · [字段定义](../../DATASET.md)*
