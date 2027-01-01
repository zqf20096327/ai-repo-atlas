# gary23w/agent-garrett

⭐ 128 · Zig · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**本地执行工具的桌面 AI agent 客户端**

单程序 `garrett` 启动本地服务器并打开桌面窗口，提供可执行 shell 命令、读写文件、抓取网页的聊天 agent，以及定时任务、多 agent 协作（swarms，需 Max plan）、蓝队防御提示词等。默认使用官方托管账号模型，也支持接入自建本地推理服务器的 Local mode，并可通过浏览器扩展驱动后台标签页。覆盖 Windows/macOS/Linux/移动端 Web，另可从 Zig 源码构建。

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

- 可执行 shell 命令、Python、读写文件与抓取网页的本地聊天 agent
- 支持接入自建本地模型服务器的 Local mode（跳过登录与托管回退）
- 多 agent 协作 swarms 与定时任务调度
- Neovim RPC 编辑器共享与浏览器扩展控制

## 适用场景

- 让 agent 在本机代为执行命令、读写文件
- 按计划定时运行提示词任务
- 接入自己的本地推理服务器进行私密对话
- 多个 agent 协作完成同一目标

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. By default, chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L44: - **Local mode** lets you use your own model server or provider without a Garrett account. Choose

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 12 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 129
    line [119, 121, 122, 123, 124, 125, 126, 125, 126, 127, 128, 128]
```

2026-12-13 119 → 2027-01-01 128（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `528d7c889c34` · [字段定义](../../DATASET.md)*
