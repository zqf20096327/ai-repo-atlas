# gary23w/agent-garrett

⭐ 125 · Zig · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**连接托管账号的本地 AI agent 桌面应用**

一个 Zig 编写的单程序桌面应用：启动本地服务器并承载桌面窗口，提供可执行 shell 命令、读写文件、抓取网页的聊天，以及定时任务、多 agent 协作的 swarm（需 Max 订阅）和浏览器扩展联动。桌面聊天默认走托管推理并计入订阅额度，也可用 garrett private 命令接入用户自建的本地推理服务器并跳过登录。覆盖 Windows/macOS/Linux/移动 Web 端，本地工具执行在桌面端。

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

- 聊天可执行本地工具：shell、Python、文件读写、网页抓取
- 定时任务与多 agent swarm 协作（swarm 需 Max plan）
- garrett private 模式可接入自建本地推理服务器并跳过登录
- 可选浏览器扩展用用户自身登录态驱动后台标签页

## 适用场景

- 在本地电脑上运行能操作文件和命令的 AI 聊天助手
- 给 prompt 设置定时计划自动执行
- 多个 agent 协作完成同一目标
- 通过自建本地模型服务器做隐私优先的对话

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. Regular chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L41: - **Desktop chat uses hosted inference.** Requests count against your allowance and credits.

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 118 --> 127
    line [119, 121, 122, 123, 124, 125, 126, 125, 125]
```

2026-12-13 119 → 2026-12-24 125（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fa9fddd3966f` · [字段定义](../../DATASET.md)*
