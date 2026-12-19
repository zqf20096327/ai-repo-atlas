# MarimerLLC/rockbot

⭐ 40 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/MarimerLLC/rockbot) · 组织维护

**云端自主运行的私人 AI agent：代管邮件日历与定时任务**

以三个容器运行的云端个人 agent：host（内核、会话、模型循环、定时任务）、bridge（集中保管全部凭据并作为访问 MCP/A2A 的唯一出口）、sandbox（模型生成代码的隔离执行环境）。模型本身不持有任何密钥，写出的命令只能在无外网的沙箱内运行，安全边界由代码实现（审批门、预算、沙箱）。支持 MCP 服务器接入、A2A agent 互通、OAuth 登录、文件暂存传输，通过 Docker Compose 部署，用 CLI 或浏览器客户端交互；Windows 下初始化脚本需 Git Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bridge 集中持有全部密钥，agent 内核与模型均不接触凭据
- 模型生成的命令仅在无外网的沙箱容器中运行
- 通过 MCP 与 A2A 双向集成，支持审批门、文件暂存与 OAuth 登录
- Docker Compose 三容器部署，CLI 与浏览器客户端两种交互方式

## 适用场景

- 让 agent 读写邮件、日历与文件并执行定时任务
- 接入自己的 MCP 服务器并限制可用工具
- 让 agent 在沙箱里生成并执行脚本处理工作区文件
- 在本地运行 OpenAI 兼容端点作为模型后端

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: RockBot is a personal AI agent that works for you around the clock: it chats with you, reads
> L20: - **MCP and A2A are the integration surfaces,** in both directions, including callbacks:
> L27: works with frontier models (Anthropic) and self-hosted ones (any OpenAI-compatible endpoint).

## 星数曲线

```mermaid
xychart-beta
    title "MarimerLLC/rockbot 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-29", "2026-12-19"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-20 38 → 2026-12-19 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c72d36d097b6` · [字段定义](../../DATASET.md)*
