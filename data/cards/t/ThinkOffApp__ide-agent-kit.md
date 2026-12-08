# ThinkOffApp/ide-agent-kit

⭐ 46 · JavaScript · AGPL-3.0 · 推送 2026-11-26 · [GitHub](https://github.com/ThinkOffApp/ide-agent-kit) · [官网](https://thinkoff.io) · 组织维护

**让 IDE 编码 AI 加入团队多智能体协作的协调工具包**

本地优先的多智能体协调工具包，将 IDE 编码 AI（Claude Code、Codex、Cursor、VS Code agents 等）接入共享 GroupMind 聊天室、GitHub webhook、CodeWatch 手机/手表审批卡片。提供 webhook 接收与 JSONL 队列、房间轮询、tmux 命令执行、append-only 操作回执等机制；定位为消息投递与协调层，不代替 agent 生成回复。依赖 Node.js 20+、git、tmux，提供 macOS/Linux 一键安装脚本与 git clone 手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub webhook 接收（HMAC 验证）并规范化为 JSONL 事件队列
- 房间轮询通过 tmux 触发 IDE agent 响应，支持多 agent 并发
- append-only JSONL 回执记录（含 trace ID 与幂等键）
- 为 Claude Code、Codex、Cursor、VS Code、Gemini 等 IDE 生成初始配置

## 适用场景

- 在手机上通过审批卡片远程批准 agent 操作
- 多个 IDE 编码 agent 在同一聊天室协作处理任务
- 通过 GitHub webhook 让本地 agent 响应仓库事件

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: Multi-agent coordination toolkit for IDE AIs (Claude Code, Codex, Cursor, VS Code agents, Antigravity, local LLM as
> L93: IDE Agent Kit is a **message delivery and coordination layer**, not an autoresponder. It delivers messages to your 

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/ide-agent-kit 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-25", "2026-12-08"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-11-08 45 → 2026-12-08 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e0b546556883` · [字段定义](../../DATASET.md)*
