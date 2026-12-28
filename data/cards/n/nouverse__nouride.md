# nouverse/nouride

⭐ 139 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/nouverse/nouride) · [官网](https://nouride.com) · 组织维护

**在小型设备上运行多智能体 AI 的单守护进程**

Nouride 以单个二进制守护进程在本机运行多个 AI agent，每个 agent 可配置各自的个性、模型、聊天渠道与工具；通过 Telegram、Discord、WhatsApp 或内置 web dashboard 交互。内置内存上限 64MB 的资源控制、危险命令审批、自主任务清单、本地记忆存储、技能/连接器池，以及可选的 Nougate LLM 网关（用已有订阅账号代替 API key）。面向在自有小型设备（树莓派、NUC 等）上自托管 agent 的 homelab 用户；注意 Pro 版组件不在开源仓库中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制守护进程，64MB 内存上限、空闲 CPU 占用低于单核 1%
- 每个 agent 独立配置模型、聊天渠道与工具；多 agent 同房间可 @ 指定
- Nougate 网关支持用 Claude/ChatGPT/Copilot/Gemini/Kiro 订阅账号代替 API key
- 对话、记忆与密钥留在本机，密钥静态加密

## 适用场景

- 在树莓派或迷你主机上自托管多个 AI agent
- 通过 Telegram/Discord/WhatsApp 与本机 agent 对话
- 让 agent 自主执行带清单的定时任务并审批危险操作

## 场景标签

`多智能体` `聊天机器人` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: Nouride runs a few AI agents on a small box you own, and uses very little of it.
> L25:  A few agents, each its own. Every agent has its own personality, model, chat apps and tools. They all run in
> L146: Every install carries the Nougate LLM gateway in the same process: model calls answered from inside the daemon, wi

## 星数曲线

```mermaid
xychart-beta
    title "nouverse/nouride 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28"]
    y-axis "stars" 119 --> 140
    line [120, 122, 124, 126, 127, 130, 132, 134, 136, 137, 138, 139, 139]
```

2026-11-29 120 → 2026-12-28 139（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e096c29dffd7` · [字段定义](../../DATASET.md)*
