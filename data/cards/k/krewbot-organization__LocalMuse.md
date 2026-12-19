# krewbot-organization/LocalMuse

⭐ 30 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/krewbot-organization/LocalMuse) · [官网](https://krewbot.com) · 组织维护

**自托管的个人 AI 助手：数据留在你自己的机器上**

Krewbot 的开源代码（localmuse），包含服务器、Mac 与 iPhone 应用、内嵌 Tailscale 节点与 Docker 镜像。聊天、记忆（Markdown wiki、每次回复后提交 git）、邮件日历、浏览器操作等功能由服务器持有，一人一服务器；模型调用按需发送——可用 Claude 订阅或 Anthropic/OpenAI/OpenRouter/Google key。agent 引擎为 Claude Agent SDK 或 OpenCode，工具经 MCP 提供，敏感操作（发信、付款、删除等）需逐项批准，机密存 Keychain 不发给模型。远程访问经端到端加密 WebRTC 中继，自建应用不可用该中继。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆为可编辑的 Markdown wiki，每次回复后提交 git
- 支持 Claude Agent SDK 或 OpenCode 引擎，工具经 MCP 提供
- 敏感操作逐项批准机制，机密只存 Keychain/加密存储
- Mac/iPhone 应用与服务器经 TLS 固定证书或 E2E 加密中继连接

## 适用场景

- 在自己机器上运行一个了解你的邮件、日历和项目的个人助手
- 让助手在浏览器中代办事务并保留人工审批环节
- 通过 Mac/iPhone 应用远程访问家中的助手服务器

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **`localmuse` is the open-source code for Krewbot**, a personal assistant you run yourself.
> L10: in Docker. Only what a reply needs goes to the model you choose: a Claude subscription, or an Anthropic,
> L68: - **The agent runs in an engine** (Claude Agent SDK or OpenCode) with Krewbot's tools over MCP. On a Mac

## 星数曲线

```mermaid
xychart-beta
    title "krewbot-organization/LocalMuse 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 33
    line [5, 7, 5, 7, 8, 13, 20, 22, 30, 31, 30, 30]
```

2026-12-05 5 → 2026-12-19 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6726ab30d608` · [字段定义](../../DATASET.md)*
