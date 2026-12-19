# MorvanZhou/agentup

⭐ 32 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MorvanZhou/agentup) · [官网](https://agentup.me) · 个人维护 · 中文 README

**像聊天软件一样调度 AI agent 团队的桌面应用**

AgentUp 是开源桌面应用（Electron + Vue）加本地 Node 运行时，以群聊形式组织 AI agent：一个 lead 协调产品、设计、前端等专长助手，任务进度保留在同一线程。支持接入本机 CLI agent（Cursor/Claude Code/Codex 等）或填入各家 API key，聊天中切换模型；桌面端可操作真实浏览器与本地应用，每步以截图卡片回显；手机通过 Web 控制台远程发任务、审批工具调用。安装通过 Releases 下载安装包，源码运行需 Node 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 群聊：lead + 各专长助手在同一线程协作
- 本地 CLI agent 或 API key 两种接入方式，聊天内切换模型
- 手机 Web 控制台远程发送任务并审批工具调用
- 真实浏览器与桌面应用操作，每步生成截图卡片

## 适用场景

- 把一个目标丢进群聊让多 agent 分工完成
- 在手机上远程给家中 Mac 派任务并审批执行
- 让 AI 操作真实浏览器（带登录态）与本地文件完成工作

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L24: |**AI group chat**|Lead + specialists, one thread for the whole job|
> L43: Connect Cursor / Claude Code / Codex on this machine, or plug in an API key. Switch models in chat without rebuildi
> L79: Open-source **desktop** (Electron + Vue) and **runtime** (local Node supervisor).

## 星数曲线

```mermaid
xychart-beta
    title "MorvanZhou/agentup 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 21 --> 33
    line [22, 23, 25, 26, 27, 28, 29, 28, 29, 30, 31, 32]
```

2026-11-20 22 → 2026-12-19 32（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0a23b78aa068` · [字段定义](../../DATASET.md)*
