# gary23w/agent-garrett

⭐ 125 · Zig · MIT · 推送 2026-12-24 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**可本地执行工具的桌面 AI agent 应用，配套托管账户**

以单一程序 `garrett` 形式提供的桌面应用：启动本地服务器并打开桌面窗口，聊天中可执行 shell 命令与 Python、读写工作目录文件、抓取网页。托管推理需登录账户并消耗额度；也提供本地推理服务器接入模式与一次性临时提问模式。支持定时任务、多 agent 协同（需 Max 计划）、网页聊天导入、可选浏览器扩展驱动后台标签页。跨 Windows/macOS/Linux/移动 Web 分发，MIT 许可，源码用 Zig 0.16 构建。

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

- 聊天内本地运行 shell/Python、文件读写与网页抓取
- 支持 `garrett private` 接入自建本地推理服务器并跳过登录
- 定时任务与多 agent swarm 协同（swarm 需 Max 计划）
- 提供 winget/brew/APT/Flatpak 等多种安装渠道与签名脚本

## 适用场景

- 让聊天 agent 在本机代为执行命令与文件操作
- 按计划定时运行提示词任务
- 在隐私模式下把对话发给自托管模型服务器
- 多 agent 围绕一个目标协同工作

## 场景标签

`AI 助手` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. Regular chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L43: - **Desktop chat uses hosted inference.** Requests count against your allowance and credits.

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 118 --> 127
    line [119, 121, 122, 123, 124, 125, 126, 125, 125]
```

2026-12-13 119 → 2026-12-25 125（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `28e314fd83fa` · [字段定义](../../DATASET.md)*
