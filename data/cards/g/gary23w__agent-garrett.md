# gary23w/agent-garrett

⭐ 123 · Zig · MIT · 推送 2026-12-15 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**本地执行工具、云端托管的 Agent 桌面客户端**

Agent Garrett 的桌面端程序，用户登录账号后可在本机使用聊天、定时任务与多 Agent 协作（swarm）。模型请求全部发往官方托管服务并计入套餐额度，不提供本地或自定义模型；工具执行在本地，聊天可运行 shell 命令与 Python、读写工作目录文件、抓取网页。程序本身是一个可执行文件，启动本地服务器并叠加桌面窗口，用 Zig 编写。需要有效套餐才能使用，可选浏览器扩展让应用驱动用户浏览器的一个后台标签页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可执行操作的聊天：本地运行 shell 命令、Python、读写文件、抓取网页
- 定时任务与多 Agent 协作（swarm 需 Max 套餐）
- 模型托管在官方服务，工具在用户本机执行
- 可选浏览器扩展，用用户自身登录态驱动后台标签页

## 适用场景

- 在本机让 Agent 代为执行命令、写文件、查网页
- 按计划自动运行某个提示词任务
- 多个 Agent 协同完成一个目标
- 在桌面端继续网页端的聊天记录

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app. Sign in with your Agent Garrett account and work from your own computer:
> L30: - **The model is hosted.** Every model request goes to Agent Garrett under your sign-in and counts

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 118 --> 124
    line [119, 121, 122, 123]
```

2026-12-13 119 → 2026-12-17 123（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `07263af4e397` · [字段定义](../../DATASET.md)*
