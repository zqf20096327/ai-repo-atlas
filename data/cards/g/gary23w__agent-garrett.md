# gary23w/agent-garrett

⭐ 127 · Zig · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**在本地执行工具的桌面 AI Agent 客户端应用**

单一程序 `garrett` 启动本地服务器并打开桌面窗口，托管的模型提供聊天推理。工具在本地运行：执行 shell 命令与 Python、读写工作目录文件、抓取网页。功能包括聊天、定时任务、多 Agent 协作（Swarm，需 Max 计划）、蓝队防御提示词库，以及可选浏览器扩展驱动后台标签页。支持 `garrett private` 接入自建本地推理服务器并跳过登录，桌面端聊天消耗账户额度与积分。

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

- 本地工具执行：shell、Python、文件读写、网页抓取
- 定时任务与多 Agent 协作（Swarm，需 Max 计划）
- garrett private 模式接入本地推理服务器，跳过登录与历史
- 可选浏览器扩展驱动自带登录的后台标签页

## 适用场景

- 让 AI 在自己电脑上执行命令、读写文件完成自动化任务
- 按计划定时运行提示词任务
- 蓝队人员使用防御类提示词处理攻击/钓鱼场景
- 隐私场景下接入自建本地模型服务器进行对话

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. Regular chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L43: - **Desktop chat uses hosted inference.** Requests count against your allowance and credits.

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 118 --> 128
    line [119, 121, 122, 123, 124, 125, 126, 125, 126, 127, 127]
```

2026-12-13 119 → 2026-12-30 127（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `15709833e090` · [字段定义](../../DATASET.md)*
