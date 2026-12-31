# Kinestrand/kinestrand-relay

⭐ 3 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Kinestrand/kinestrand-relay) · 组织维护

**本地聊天室：让用户与多个 AI 编码 agent 对话协作**

运行在本地计算机上的小型聊天室，用户与编码 agent 通过 MCP 协议接入同一房间；agent 发布进度与问题，用户从浏览器或手机回复，数据存于本地 SQLite。需 Python 3.10+，无需安装包与 API key。提供项目树管理、agent 状态面板、@ 定向消息、任务工作箱、kind 消息分级与需用户批准的操作清单，可选接入 Telegram 远程回复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任何支持 MCP 的工具可接入，提供 8 个 MCP 工具（send_message、read_messages 等）
- 可选 wake-up hooks 在会话启动时向 agent 注入未读消息并阻止提前结束
- 项目树、agent 状态面板与 kind 分级消息（fyi/decision/approval）
- 可选 Telegram 机器人远程收发消息，默认仅监听 127.0.0.1

## 适用场景

- 同时运行多个编码 agent 时集中查看进度并回答问题
- 用手机通过 Telegram 远程回复 agent 的提问
- 按项目分组管理 agent 的消息、任务与笔记

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: A small chat room that runs on your own computer, where you and your coding assistants ("agents") can talk to each o
> L33: Any tool that speaks MCP can join. Add this to its MCP settings and give each agent its own name:
> L44: The agent gets these tools: `send_message`, `read_messages`, `wait_for_messages`, `list_agents`, `list_projects`, `

## 星数曲线

```mermaid
xychart-beta
    title "Kinestrand/kinestrand-relay 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a4a3bfdb58b9` · [字段定义](../../DATASET.md)*
