# d3ara1n/asterism

⭐ 69 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/d3ara1n/asterism) · [官网](https://asterism.dearain.dev) · 个人维护

**桌面画布环境：为 agent 组织资源并协作推进工作**

基于 Electron 的桌面 agent 环境：在一张画布上创建 agent，并用有向链接将其关联到文件夹、笔记、终端、外部服务等资源；链接决定 agent 的可见上下文，未链接内容不进入。会话历史记录于本地 SQLite，可浏览并从早前节点分支。多 agent 可共享材料、互相通信、跨会话 Mesh 通道协作。资源、工具、模型预设与新范式均通过公开 Plugin SDK 加载，内置插件无私有宿主权限。提供 macOS/Windows/Linux 安装包，本地开发需 Node.js 22/24/26+ 与 npm。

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

- 有向链接决定 agent 可见资源与通信对象，未链接不进上下文
- 本地 SQLite 会话历史树，可从任一早前回合分支
- 插件体系：资源、工具、视图、agent 范式统一经公开 SDK 加载
- 支持 Telegram/Discord/Slack/QQ 消息桥接与 MCP 服务器调用

## 适用场景

- 在同一画布上为多个 agent 编排文件、终端与外部服务
- 多 agent 协作会话中交接任务并保留可追溯的历史分支
- 以 MCP 和消息桥接把 agent 接入已有工具与聊天平台

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: Asterism is a desktop agent environment. Create an agent directly on the canvas and link it to the folders, notes, 
> L29: - **Paradigms are plugins** — The bundled `asterism.builtin` plugin holds no private host privileges. Resources, to
> L59: After launching, configure a model provider in **Settings** (Anthropic, OpenAI, or compatible relays), start a sess

## 星数曲线

```mermaid
xychart-beta
    title "d3ara1n/asterism 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 5 --> 74
    line [10, 13, 61, 66, 67, 68, 69, 69]
```

2026-12-20 10 → 2026-12-30 69（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b2574a4e9a74` · [字段定义](../../DATASET.md)*
