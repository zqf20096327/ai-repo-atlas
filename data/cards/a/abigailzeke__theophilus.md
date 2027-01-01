# abigailzeke/theophilus

⭐ 5 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/abigailzeke/theophilus) · 个人维护

**自托管个人 AI 代理：持久记忆的单用户助手**

面向单一用户的自托管个人 AI 代理，运行在用户自己的机器上。用户在一个持续对话中交流，代理通过 Mind Palace 组件记录全部对话，按天整合为事件、人物画像与日/周摘要，会话开始时注入上下文并可按需检索。记忆以加密 SQLite 存储在用户本机。它以 Claude Code 作为 provider，使用用户已有的 Claude 订阅，无需 API key；工具权限通过用户授权的 grants 控制。支持 Docker 或 macOS 源码安装，App 可在桌面与手机浏览器打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mind Palace 记忆组件：对话整合为事件、人物画像与日/周摘要
- 记忆以加密 SQLite 存储在用户本机，可被用户更正替换
- 基于 grants 的工具权限控制（一次/永久/可撤销）
- 使用 Claude Code 作为 provider，无需 API key

## 适用场景

- 在一台自有设备上运行一个长期记得个人背景的助手
- 让代理调用 MCP 服务器与账号连接器时逐项审批权限
- 通过 Tailscale 在手机上私有网络访问同一代理

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-hosted personal AI agent that never forgets.**
> L5: Theophilus is a personal AI agent for one user, and it runs on the user's own machine. The user talks to it in one c
> L13: - **It remembers, so the user never explains twice.** Mind Palace, the memory component, records every conversation

## 星数曲线

```mermaid
xychart-beta
    title "abigailzeke/theophilus 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `43f22935a4a4` · [字段定义](../../DATASET.md)*
