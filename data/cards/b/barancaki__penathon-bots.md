# barancaki/penathon-bots

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-10-29 · [GitHub](https://github.com/barancaki/penathon-bots) · [官网](https://penathon.co) · 个人维护

**将 Claude Code 与 Codex 变成持久 AI 队友的本地桌面应用**

基于 Electron 的本地优先桌面应用，把 Claude Code 与 Codex CLI 包装为可持久存在的 AI 队友：通过 Chief 机器人以对话方式创建和管理队友，提供按机器人的 Markdown 定义与记忆、项目文件夹权限（Reader/Writer/Full）、定时例程与工作报告、多人群聊与任务交接、MCP 连接管理及 Telegram 桥接。数据存于本机 SQLite，无需部署服务器；需用户自己的 CLI 登录或 API key，模型用量费用由用户承担。macOS 仅提供 Apple Silicon 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chief 机器人通过对话创建并协调队友，含审批卡片机制
- 按机器人分配文件夹 Reader/Writer/Full 权限
- 支持定时例程、工作报告、群聊房间与 @提及交接
- 本地 SQLite 存储、Telegram 桥接、土耳其语/英语界面

## 适用场景

- 为日常项目维护组建一组持久 AI 队友并分配文件夹权限
- 设置定时例程让机器人定期检查并汇报笔记更新
- 通过 Telegram 手机端与机器人对话并处理审批

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Turn Claude Code and Codex into a team of persistent AI teammates. Open source, local-first, free.
> L18: - **Bots & Chief:** persistent Markdown bot definitions, custom avatars and personalities, per-bot memory, streamin

## 星数曲线

```mermaid
xychart-beta
    title "barancaki/penathon-bots 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6fb8bfc564df` · [字段定义](../../DATASET.md)*
