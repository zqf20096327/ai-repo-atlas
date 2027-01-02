# chalie-ai/chalie

⭐ 26 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/chalie-ai/chalie) · [官网](https://chalie.ai) · 组织维护

**本地运行的个人 AI 助手：带长期记忆与 Allow/Ask/Deny 规则**

开源个人 AI，运行在用户自己的机器上，可接入用户自选的模型，声明零遥测。功能覆盖：任务规划与后台 subagent 委派、跨会话的自我记忆管理、每步操作受 Allow/Ask/Deny 策略约束、驱动真实浏览器并可接管。接入渠道包括 Web、Mac 与 iPhone 应用、Telegram 和 iMessage。提供一键安装脚本、Mac 安装包及从源码运行（Python/uv），采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 后台 subagent 处理长任务的规划与委派机制
- 所有操作按用户设定的 Allow/Ask/Deny 规则执行
- 自主写入并整理长期记忆，跨会话延续
- 支持浏览器操作可视化并可由用户接管

## 适用场景

- 在本地部署一个仅按我设定规则行动的个人 AI 助手
- 通过 Telegram 或 iMessage 随时与自己的助手交互
- 让助手记忆日常上下文并在后续对话中延续任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  An open-source personal AI that runs on your own machine. It remembers what matters, gets work done, and acts only 
> L21: - **Plans and delegates.** Tracks a job in a live task list and hands longer work to background subagents while you
> L23: - **Acts within your rules.** Every action is Allow, Ask or Deny, and you set which. → Policies

## 星数曲线

```mermaid
xychart-beta
    title "chalie-ai/chalie 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-04 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `49b2a89500d4` · [字段定义](../../DATASET.md)*
