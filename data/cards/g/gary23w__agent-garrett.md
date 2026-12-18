# gary23w/agent-garrett

⭐ 124 · Zig · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**在本地执行工具的桌面 AI agent 应用，配合托管账户使用**

单一程序 `garrett` 启动本地服务器并打开桌面窗口，提供可执行 shell 命令、Python、读写文件与抓取网页的聊天，以及定时任务与多 agent 协作的 swarms（需 Max plan）。桌面聊天默认走托管推理并计入账户额度；也可通过 `garrett private` 连接自建的本地推理服务器，跳过登录、工具与历史记录。分发覆盖 Windows/macOS/Linux 及移动端 web app，支持 Microsoft Store、Homebrew、多发行版仓库与安装脚本。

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

- 聊天可本地运行 shell/Python、读写文件并抓取网页
- 定时任务与多 agent 协作 swarms（swarms 需 Max plan）
- 提供 `garrett private` 模式接入用户自建的本地推理服务器
- 可选浏览器扩展驱动用户自己浏览器中的一个后台标签页

## 适用场景

- 让 agent 在自己电脑上代为执行命令与文件操作
- 给 prompt 设定计划并定时自动运行
- 通过本地推理服务器做不经过托管账户的私密对话
- 多个 agent 协作推进同一目标

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. Regular chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L40: - **Desktop chat uses hosted inference.** Requests count against your allowance and credits.

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 118 --> 125
    line [119, 121, 122, 123, 124]
```

2026-12-13 119 → 2026-12-18 124（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e459e2e4d643` · [字段定义](../../DATASET.md)*
