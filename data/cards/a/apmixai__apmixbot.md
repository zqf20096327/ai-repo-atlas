# apmixai/apmixbot

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/apmixai/apmixbot) · [官网](https://bot.apmix.ai/) · 组织维护

**自托管多 Bot 协作桌面应用：自定义 Bot 分工并用模型 API 驱动**

一个在本地运行多 AI Bot 的应用：用户创建 Bot、为每个 Bot 指定角色与模型，通过单聊与群聊让它们协作。以 Electron 桌面应用（Windows/macOS）或 Docker 镜像（Linux/NAS/服务器）形式提供；Bot 可互派任务、共享 MCP 服务器与技能库，各自保留记忆。模型侧接入任意 OpenAI 或 Anthropic 兼容 API 端点，API key 存于本地凭据库。数据全部留在本机，无账号与遥测；Bot 消耗用户自己的模型配额并可在授权下读写文件与运行命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群聊多 Bot 协作：@ 指派任务、任务进度在群内同步
- 每个 Bot 独立绑定模型与记忆，主 Bot Chief 管理团队
- 共享 MCP 服务器/技能库，本地 MCP 命令需用户批准
- 支持任意 OpenAI/Anthropic 兼容 API，key 存本地

## 适用场景

- 在桌面或 NAS 上自托管一支可协作的 AI Bot 团队
- 为不同 Bot 配不同模型并按时间/Bot/模型统计 token 用量
- 通过 MCP 与技能扩展 Bot 能力做本地文件与命令任务

## 场景标签

`多智能体` `聊天机器人` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: ApmixBot is a team of AI bots: you create your own bots, then talk and work with them. It runs as a desktop app for 
> L57: A group chat gets several bots to work together, at a higher cost. So every group chat has an admin: it answers you
> L73: Settings → **Capabilities** is a shared library of MCP servers, skills and packs. Add a capability to a Bot in its 

## 星数曲线

```mermaid
xychart-beta
    title "apmixai/apmixbot 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bb638caa4012` · [字段定义](../../DATASET.md)*
