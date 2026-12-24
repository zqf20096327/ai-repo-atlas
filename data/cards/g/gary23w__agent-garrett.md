# gary23w/agent-garrett

⭐ 125 · Zig · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**桌面 AI agent 应用：本地执行工具，托管模型驱动聊天/定时任务/多 agent**

单一 Zig 程序 `garrett`，在本机启动服务器并打开桌面窗口。聊天可执行 shell 命令与 Python、读写工作目录文件、抓取网页；支持定时任务（按计划运行 prompt）、多 agent 协作（swarms，需 Max plan）、可选浏览器扩展驱动后台标签页。桌面聊天默认使用托管推理并计入额度；`garrett private` 可连接用户自备的本地推理服务器并跳过登录与托管回退。分发覆盖 Windows/macOS/Linux/移动 Web 应用，也可用 Zig 0.16 从源码构建。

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

- 本地运行工具：shell、Python、文件读写、网页抓取
- 定时任务与多 agent swarms 协作（swarms 需 Max plan）
- private 模式接入自备本地推理服务器，跳过登录与历史
- winget/brew/APT/DNF/Flatpak/AppImage 等多平台安装渠道

## 适用场景

- 让桌面 agent 代为执行本机命令与文件操作
- 按计划定时运行固定 prompt 任务
- 多个 agent 协作完成同一目标
- 用本地推理服务器做不经过托管的私密聊天

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. Regular chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L26: - **Swarms.** Several agents working one goal together. Swarms need the Max plan, and only
> L47: Models: `cyber-general-1` is the default. In **Settings > Models** you can choose the model for coding,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `f7cedcc7e3e4` · [字段定义](../../DATASET.md)*
