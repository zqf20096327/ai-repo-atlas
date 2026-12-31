# rakgoorak/SuperAi-RAKKYXD

⭐ 15 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/rakgoorak/SuperAi-RAKKYXD) · [官网](https://rakgoorak.github.io/SuperAi-RAKKYXD/) · 个人维护

**面向开发者的多 AI 编码助手统一桌面工作区**

基于 Electron（Node.js 构建）的开源桌面应用，将 Claude Code、Codex、Antigravity、OpenCode、Freebuff 及本地 Ollama 等 CLI 会话整合进同一工作区，结合项目文件夹、终端与预览。提供三种工作模式：主 Agent 派发任务给 1–6 个子代理的团队模式、多会话 Chat、以及向 1–5 个 Agent 同时提问并对比回答的 Multi-AI Chat。附带 Checkpoints 回滚、逐段审阅文件改动、Git worktree、内置浏览器/Computer use、本地 Whisper 听写、用量与配额查看等工具。不运行 AI 中继服务器，提示词由所选 provider 处理。Windows/macOS 提供安装包，需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模式：AI 团队（主 Agent + 1–6 子代理）、多会话 Chat、Multi-AI Chat 对比回答
- Checkpoints 回滚项目文件与逐 hunk 审阅/撤销 AI 文件改动
- 浏览器面板连接 Chrome/Edge，及带权限控制的 opt-in Computer use
- 本地 Whisper 听写与 mcpServers JSON 跨多个 AI 粘贴

## 适用场景

- 在同一工作区管理多个 AI 编码 CLI 会话与项目文件夹
- 把大任务派给主 Agent 并由多个子代理协作完成
- 向多个 AI 同时提问并对比、合成回答
- 通过本地 Ollama 在设备上运行模型会话

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: SuperAi &amp; RAKKYXD is an open-source desktop workspace for people who work across several AI coding assistants. 
> L26: It supports Claude Code, Codex, Antigravity (<code>agy</code>), OpenCode, Freebuff and local Ollama. Provider avail
> L33: |**Chat**|Working across CLI and terminal sessions|Open multiple sessions for a project and choose the provider, mo

## 星数曲线

```mermaid
xychart-beta
    title "rakgoorak/SuperAi-RAKKYXD 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `74aa3bcb1f92` · [字段定义](../../DATASET.md)*
