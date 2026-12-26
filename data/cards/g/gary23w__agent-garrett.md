# gary23w/agent-garrett

⭐ 126 · Zig · MIT · 推送 2026-12-26 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**在本地电脑执行工具的桌面 AI Agent 客户端**

Agent Garrett 是一个桌面应用程序，单一程序 `garrett` 同时启动本地服务器与桌面窗口。聊天功能可执行 shell 命令与 Python、读写工作目录文件、抓取网页；桌面聊天使用托管推理，需要账户计划与额度。支持定时任务、多 agent 协作 swarm（需 Max 计划）、蓝队防御提示词、浏览器扩展驱动后台标签页。提供 `garrett private` 本地推理模式，可接入用户自建推理服务器，跳过托管登录与工具。提供 Windows/macOS/Linux/移动 Web 应用多渠道安装。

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

- 本地执行工具的聊天：运行 shell/Python、读写文件、抓取网页
- `garrett private` 命令接入用户已有的本地推理服务器
- 定时任务与多 agent swarm 协作（swarm 需 Max 计划）
- 支持 winget/brew/APT/Flatpak/安装脚本/源码构建等多种安装方式

## 适用场景

- 让 AI 在本地电脑上代为执行命令与文件操作
- 按计划定时运行提示词任务
- 多个 agent 协作完成同一目标
- 通过本地模型服务器进行隐私优先的对话

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. Regular chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L49: Models: `cyber-general-1` is the default. In **Settings > Models** you can choose the model for coding,

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 118 --> 127
    line [119, 121, 122, 123, 124, 125, 126, 125, 126]
```

2026-12-13 119 → 2026-12-26 126（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `25f0c03012ff` · [字段定义](../../DATASET.md)*
