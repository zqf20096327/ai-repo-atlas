# openmousse/openmousse

⭐ 12 · Python · AGPL-3.0 · 推送 2026-11-08 · [GitHub](https://github.com/openmousse/openmousse) · [官网](https://openmousse.ai) · 组织维护 · 中文 README

**自托管的个人 AI 代理工作区，支持与其他人的代理跨服务器协作**

OpenMousse 是一个可部署在自己机器或云服务器的开源个人 AI 代理平台：对话、记忆与健康数据存储在本地服务器上。核心机制包括朋友间 server-to-server 的 A2A 1.0 协议连接（消息签名并端到端加密）、Reception 代理按关系分层应答、所有承诺类动作需用户审批的收件箱机制、Doorman 出站过滤检查代理发出的每一行内容、共享快照对隐私字段打码。工作区内含主聊天、多代理会议、看板、长期记忆树（以 MCP server 形式暴露）。服务器为 FastAPI，客户端为 Expo（iPhone TestFlight/Android APK/Web）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 A2A 1.0（Linux Foundation 开放协议，JSON-RPC）与他人的代理 server-to-server 协作
- 消息签名 + 端到端加密，无公网地址时经 relay 仅转发密文
- 记忆树以 MCP server 形式暴露给其他 AI 工具
- Reception 无工具权限、承诺类动作一律等待用户审批，Doorman 出站审查

## 适用场景

- 与项目伙伴的代理协调会议时间、共享脱敏的工作快照
- 在自己服务器上保存对话与记忆数据，用自有模型密钥运行代理
- 在朋友群里各带代理讨论并逐人确认决定

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **An open-source, shareable workspace where your agents work with other people's agents over A2A.**
> L11: OpenMousse runs on your own machine or cloud server, keeping your conversations, memory, and health data on your se
> L44: - **The memory tree.** What matters from all of this (facts, preferences, decisions) becomes leaves that keep their

## 星数曲线

```mermaid
xychart-beta
    title "openmousse/openmousse 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-21 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5dd0728cac8d` · [字段定义](../../DATASET.md)*
