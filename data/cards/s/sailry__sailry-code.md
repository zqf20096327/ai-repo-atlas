# sailry/sailry-code

⭐ 26 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sailry/sailry-code) · [官网](https://sailry.dev) · 组织维护 · 中文 README

**面向开发者的纯 Go 原生 AI 编码工作站与多 Bot 团队桌面**

以纯 Go 编写、GPU 原生渲染的桌面应用（无 Electron/Node.js/WebView），在本机或远程 Linux/GPU 服务器上运行编码 Bot 与多 Bot 协作组。核心机制包括：libp2p 端到端加密 P2P 连接桌面与手机（带中继回退，无需端口转发/VPN）、sailry-host 后台服务在断开连接后继续执行任务、BYOK 接入多种模型端点、Git worktree 隔离与任务卡跨仓库分发。桌面端支持 macOS 13+/Windows 10+，Host 支持 macOS/Linux，处于早期预览阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Go 原生 GPU 渲染桌面，零 Electron/Node.js/WebView
- libp2p 端到端加密 P2P 连接，支持中继回退与手机扫码配对
- 多 Bot 协作组：每 Bot 独立模型/提示词/技能，Bot Market 内置市场
- 集成 Files、Git hunk 暂存、终端、数据库（PostgreSQL/MySQL/SQLite）、SSH/SFTP 工作台

## 适用场景

- 在笔记本或远程 GPU 服务器上运行编码 Bot 处理仓库任务
- 通过手机扫码跟进会话、审批工具调用、查看 Git diff
- 跨多个仓库分发任务卡并保持 Git worktree 隔离
- 在本地管理数据库、SSH 连接与代码工作流

## 场景标签

`编码 Agent` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: Run dedicated coding Bots and multi-Bot squads right where your code lives—on your laptop, office machine, or remot
> L50: |**Multi-Bot Squads & Market**|Specialist Bots with per-Bot models, prompts, and skills; `@` mentions, parallel sub

## 星数曲线

```mermaid
xychart-beta
    title "sailry/sailry-code 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 27
    line [17, 18, 19, 21, 23, 24, 25, 24, 25, 26, 26]
```

2026-12-12 17 → 2027-01-02 26（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e880efdbb75` · [字段定义](../../DATASET.md)*
