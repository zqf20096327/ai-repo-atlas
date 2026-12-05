# nouverse/nouride

⭐ 126 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/nouverse/nouride) · [官网](https://nouride.com) · 组织维护

**单守护进程托管多个 AI agent，面向小型设备与家庭服务器**

以单一二进制守护进程形式在本机运行多个 AI agent，每个 agent 有独立的个性、模型、聊天渠道与工具配置。支持通过 Telegram、Discord、WhatsApp 或内置 Web 仪表盘对话；含风险操作审批、自主任务（Missions）、定时任务、webhook 触发、本地记忆与技能/连接器池。内置 Nougate LLM 网关，可用已有订阅账号登录替代 API key。数据保存在本机。面向 Homelab 与迷你设备用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单守护进程运行多个 agent，起步占用 64 MB 内存
- 风险命令在聊天或仪表盘中逐次/永久审批
- 内置 Nougate LLM 网关，可用 Claude/ChatGPT/Copilot/Gemini/Kiro 订阅账号登录
- 本地存储对话、记忆与密钥，密钥静态加密

## 适用场景

- 在树莓派或迷你服务器上自托管常驻 AI agent
- 通过 Telegram/Discord/WhatsApp 与自己的 agent 对话
- 让 agent 按目标自主完成任务并留存本地记忆

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### AI agents that live on your box
> L25:  A few agents, each its own. Every agent has its own personality, model, chat apps and tools. They all run in
> L146: Every install carries the Nougate LLM gateway in the same process: model calls answered from inside the daemon, wi

## 星数曲线

```mermaid
xychart-beta
    title "nouverse/nouride 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 89 --> 129
    line [92, 97, 100, 101, 103, 104, 107, 109, 111, 113, 115, 116, 118, 120, 122, 124, 126, 126]
```

2026-11-08 92 → 2026-12-05 126（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ba3c2da40e6a` · [字段定义](../../DATASET.md)*
