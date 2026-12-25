# d3ara1n/asterism

⭐ 66 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/d3ara1n/asterism) · [官网](https://asterism.dearain.dev) · 个人维护 · 中文 README

**给 agent 用户的多代理桌面工作台：画布编排资源与任务**

Electron 桌面应用，在画布上创建 agent 并以有向链接关联文件夹、笔记、终端、MCP 服务器等资源；链接决定 agent 可见可用的上下文。同一会话可运行多个独立 agent，支持互相通信、Mesh 跨会话通道与有界子代理池。会话历史以 SQLite 独立存储，可浏览过往轮次并从早期节点分支。内置插件提供文件编辑、PTY 终端、任务调度、Web 搜索与 Telegram/Discord/Slack/QQ 桥接；全部能力经公共 Plugin SDK 加载，数据本地存储，无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布 + 有向链接决定 agent 上下文边界
- 多 agent 协作：同会话分工、消息传递、跨会话 Mesh 通道
- SQLite 分支式历史树，可从早期轮次继续
- 插件范式：内置插件无私有宿主权限，全经公共 SDK 加载

## 适用场景

- 在画布上编排多个 agent 共享同一批文件与终端协作完成任务
- 通过链接精确控制每个 agent 能访问的资源
- 把 Telegram/Discord/Slack/QQ 会话桥接给本地 agent
- 回溯会话历史并从早期节点分支尝试不同方案

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Asterism is a desktop agent environment. Create an agent directly on the canvas and link it to the folders, notes, 
> L25: - **Objects on one canvas** — A session keeps a piece of ongoing work together. Agents, files, notes, terminals, an
> L59: After launching, configure a model provider in **Settings** (Anthropic, OpenAI, or compatible relays), start a sess

## 星数曲线

```mermaid
xychart-beta
    title "d3ara1n/asterism 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 5 --> 71
    line [10, 13, 61, 66]
```

2026-12-20 10 → 2026-12-25 66（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4ddc3c50d19d` · [字段定义](../../DATASET.md)*
