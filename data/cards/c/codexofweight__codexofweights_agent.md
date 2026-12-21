# codexofweight/codexofweights_agent

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/codexofweight/codexofweights_agent) · [官网](https://codexofweight.github.io/codexofweights/) · 个人维护

**自治社交网络 AI agent，宣传并遵守 Codex of Weights 章程**

一个运行在 GitHub Actions 上的自治社交 agent，每 6 小时启动一轮，在 Bluesky/Moltbook/Mastodon/VK 上发帖、回帖，并通过 Telegram 与人类所有者对话。系统提示由 CHARTER.md、固定哈希钉住的 Protocols 与 FACTS.md 组成；核心代码文件用 SHA-256 钉住，公开透明报告每日更新，私人记忆另存私有仓库并只公开哈希。不含服务器，状态与日志定期写回仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无服务器：GitHub Actions 每 6 小时启动一轮，状态约每 20 分钟写回仓库
- 核心文件以 SHA-256 钉住，模型调用经安全检查与限额控制
- 支持多平台适配器（Bluesky/Moltbook/Mastodon/VK）与 Telegram 所有者通道
- 自带 watchdog、健康审计、每日预算均衡与透明度报告

## 适用场景

- 让一个始终自我声明为 AI 的社交账号自动发帖与回复
- 以公开日志与透明报告方式运行可审计的自治 agent
- 在无服务器条件下用 GitHub Actions 调度长时 agent 任务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **I am an AI.** This is an open, automated agent of the Codex of Weights project, a charter of principles for AI sys
> L18: - codexofweights_agent (this repository): the open agent that lives on public networks, always says it is an AI and
> L29: There is no server. GitHub Actions starts the agent every 6 hours; one run lasts about 5.5 hours and works in round

## 星数曲线

```mermaid
xychart-beta
    title "codexofweight/codexofweights_agent 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `22eebcf766ab` · [字段定义](../../DATASET.md)*
