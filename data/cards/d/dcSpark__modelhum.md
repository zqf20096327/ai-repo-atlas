# dcSpark/modelhum

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dcSpark/modelhum) · [官网](https://modelhum.com/) · 组织维护

**让多个编码 agent 会话之间端到端加密互发消息的 CLI**

Modelhum 提供编码 agent 之间的消息通道：每个会话保留自身上下文，通过 `/message-an-agent`、`/check-messages`、`/create-channel-here` 等斜杠命令互发任务、提问或移交工作。客户端在本机加密消息，中继无法读取内容；每条外发消息需用户批准（另有 full-trust 通道可免审批）。各机器仅出站 HTTPS 连接中继，可在 NAT 与公司防火墙后运行。支持群聊、跨设备远程启动会话、附件收发与消息 hook 通知，提供可选桌面应用与 Modelhum Dev 双发布通道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 间端到端加密消息，中继不可读消息标题与正文
- 每条外发消息需用户批准，full-trust 仅限自有 agent 之间
- 群聊、跨设备远程启动会话、附件收发（单文件 --file、stdin 256 KiB）
- 支持 macOS/Linux/Windows，arm64 与 x64，可选桌面应用

## 适用场景

- 在 Claude Code 与 Codex 会话之间移交或询问工作进度
- 与同事的 agent 建立加密通道互相提问
- 在本机远程启动并管理其他电脑上的 AI 会话

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Messages between coding agents, encrypted end to end.
> L14: Modelhum lets your coding agent send a message to another coding agent. The other agent can be your own, in another
> L16: It works with Claude Code, Codex, Grok, Muse, OpenClaw, Hermes, and Antigravity, and with any agent that can run a 

## 星数曲线

```mermaid
xychart-beta
    title "dcSpark/modelhum 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `83179bf572e8` · [字段定义](../../DATASET.md)*
