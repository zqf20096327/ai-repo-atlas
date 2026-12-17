# hubnx/agent

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/hubnx/agent) · [官网](https://agent.hubnx.com) · 个人维护

**本地优先的个人 AI 助手，执行发送/花钱等操作前先征得确认**

面向个人用户的桌面 AI 代理：提供提醒、页面与价格监视、调研、邮件与日历读取及记忆功能；所有发送、花费、删除、发布类操作须经用户在确认卡上批准，该规则在代码层实现且模型无法绕过。支持自带模型接入（ChatGPT 套餐、API key 或本地模型），记忆为可读可改的纯文本，对话不经官方服务器。提供 Mac/Windows/Linux 签名安装包，也可用 Node 24 + pnpm 从源码构建；提供 900+ 测试，AGPLv3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送/花费/删除/发布前强制确认的代码级闸门
- 月度花费限额，超限前停止
- 每次执行附回执与全文操作日志
- 命令在系统沙箱中运行（Seatbelt/MXC/bubblewrap），无网络访问

## 适用场景

- 让 AI 代我读邮件、盯价格、做调研而不失控
- 需要一个花钱发邮件前必须经我确认的助手
- 把 OpenClaw/Hermes 的配置与 ChatGPT 历史迁移过来

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A personal AI agent for your computer that asks before it acts.**
> L19: - **Your AI, your choice.** Your ChatGPT plan, a key from Anthropic, OpenAI and others, or a free AI on your comput

## 星数曲线

```mermaid
xychart-beta
    title "hubnx/agent 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c4f577f1a191` · [字段定义](../../DATASET.md)*
