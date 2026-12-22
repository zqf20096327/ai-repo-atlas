# JetBrains/youtrack-cli

⭐ 25 · Go · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/JetBrains/youtrack-cli) · 组织维护

**给终端用户与 AI agent 的 YouTrack 命令行客户端**

JetBrains 官方发布的 YouTrack 命令行客户端，覆盖 issue 增删改查、命令、项目、用户、知识库文章、敏捷看板、管理设置及 raw REST 调用。认证支持浏览器 OAuth 与永久 token，命令均支持 --json/--plain 输出便于脚本化，可设置 YOUTRACK_RO=1 在客户端层阻止写操作。面向终端用户之外，还内置 Agent Skill，供 Claude Code、Cursor 等编码 agent 在流水线中驱动 YouTrack。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 issue/project/article/board/user 等 20+ 命令组，并支持 raw REST 直调
- 内置 Agent Skill，通过 youtrack skill install 安装到检测到的编码 agent
- YOUTRACK_RO=1 客户端只读模式与 token 掩码输出
- 支持多实例注册、永久 token 与自动刷新的 OAuth 会话

## 适用场景

- 在终端管理 YouTrack 的 issue、项目与看板
- 让 Claude Code/Cursor 等 agent 在流水线中操作 YouTrack
- CI 脚本中以 JSON 输出与永久 token 做自动化
- 用只读模式安全地探索实例数据

## 场景标签

 · 领域:开发者工具/项目管理

## 证据(README 行号)

> L5: Command-line client for YouTrack, covering the day-to-day — issues, commands, projects, users — plus the odd jobs: k
> L152: The CLI ships with an Agent Skill that teaches coding agents (Claude Code, Cursor, and others) how to drive `youtr

## 星数曲线

```mermaid
xychart-beta
    title "JetBrains/youtrack-cli 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 15 --> 26
    line [16, 17, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-23 16 → 2026-12-22 25（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2543388f8e76` · [字段定义](../../DATASET.md)*
