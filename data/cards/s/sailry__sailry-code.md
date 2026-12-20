# sailry/sailry-code

⭐ 23 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/sailry/sailry-code) · [官网](https://sailry.dev) · 组织维护 · 中文 README

**开发者在自己机器上运行编码 Bot 团队的原生 GPU 桌面工作站**

用纯 Go 编写、原生 GPU 渲染（无 Electron/Node.js/WebView）的 AI 编码工作站与多 Bot 协作桌面应用。用户通过 BYOK 接入模型提供商，运行单个编码 Bot 或多 Bot 小队执行编码任务，桌面端包含文件、Git 分块暂存、终端、数据库与 SSH 工作台；通过 libp2p 端到端加密 P2P 连接远程 Linux/GPU 主机上的 sailry-host 后台服务，手机扫码配对后可审批工具调用、查看 diff 与终端。提供 macOS/Windows 桌面安装包、Linux 主机与移动端 APK/TestFlight，也可从源码构建。README 声明处于 early preview，建议备份重要工作。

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

- 纯 Go 原生 GPU 桌面，零 Electron/Node.js/WebView
- 多 Bot 小队：每 Bot 独立模型/提示/技能，@ 提及与并行子代理、内置 Bot Market
- libp2p 端到端加密 P2P 连接手机与远程主机，无需端口转发或 VPN
- 工程工作台：Git hunk 暂存、终端、PostgreSQL/MySQL/SQLite/SSH/SFTP，凭据不进入提示

## 适用场景

- 在笔记本或 GPU 服务器上运行编码 Bot 处理本地项目任务
- 手机远程跟进会话、审批工具调用、查看 Git diff 与实时终端
- 跨仓库派发任务卡片并用 Git worktree 隔离执行

## 场景标签

`多智能体` `编码 Agent` `GUI 自动化` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source, pure-Go native AI coding workstation and multi-Bot team desk for your own machines.
> L18: Run dedicated coding Bots and multi-Bot squads right where your code lives—on your laptop, office machine, or remot
> L50: |**Multi-Bot Squads & Market**|Specialist Bots with per-Bot models, prompts, and skills; `@` mentions, parallel sub

## 星数曲线

```mermaid
xychart-beta
    title "sailry/sailry-code 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 16 --> 24
    line [17, 18, 19, 21, 23, 23]
```

2026-12-12 17 → 2026-12-20 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `36cd9782a90f` · [字段定义](../../DATASET.md)*
