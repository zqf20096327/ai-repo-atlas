# d3ara1n/asterism

⭐ 70 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/d3ara1n/asterism) · [官网](https://asterism.dearain.dev) · 个人维护 · 中文 README

**桌面 agent 工作台：在画布上链接资源并编排多 agent 协作**

基于 Electron 的桌面 agent 环境：在画布上创建 agent，并与其所需的文件夹、笔记、终端、外部服务以有向链接相连，链接决定 agent 可见的上下文。同一会话可容纳多个独立 agent，通过消息、Mesh 通道与受限子代理池协作；会话历史存于本地 SQLite，可回看并从任意节点分叉。官方内置插件提供文件操作、PTY 终端、任务/定时、Web 搜索、MCP Host、Telegram/Discord/Slack/QQ 桥接等资源，所有能力经公开 SDK 加载。提供 macOS/Windows/Linux 安装包；链接不构成权限系统，工具以当前系统用户权限运行。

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

- 画布上有向链接决定 agent 可见资源与 agent 间通信
- SQLite 会话历史支持浏览与从早期节点分叉
- 资源/工具/模型预设/新 agent 范式均经公开插件 SDK 加载
- 内置 Telegram/Discord/Slack/QQ 外部消息桥与 MCP Host

## 适用场景

- 把不同文件夹、终端与服务的上下文按需链接给 agent
- 让多个 agent 共享同一批材料并互相交接任务
- 在本地维护会话历史并从任意节点分叉继续
- 将 agent 接入 Telegram/Discord/Slack/QQ 进行消息交互

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Asterism is a desktop agent environment. Create an agent directly on the canvas and link it to the folders, notes, 
> L29: - **Paradigms are plugins** — The bundled `asterism.builtin` plugin holds no private host privileges. Resources, to
> L59: After launching, configure a model provider in **Settings** (Anthropic, OpenAI, or compatible relays), start a sess

## 星数曲线

```mermaid
xychart-beta
    title "d3ara1n/asterism 星数(近 9 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 76
    line [10, 13, 61, 66, 67, 68, 69, 70, 70]
```

2026-12-20 10 → 2027-01-02 70（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0d94cb952903` · [字段定义](../../DATASET.md)*
