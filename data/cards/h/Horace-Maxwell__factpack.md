# Horace-Maxwell/factpack

⭐ 275 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Horace-Maxwell/factpack) · [官网](https://horace-maxwell.github.io/factpack/) · 个人维护 · 中文 README

**自托管个人每日新闻简报助手，夜间读源并推送带核验的简报**

自托管的消息简报 agent：夜间读取约 400 个新闻、AI 实验室、Hacker News、GitHub、arXiv 与市场来源，经 LLM 分拣与主编挑选，每天早晨向 Discord、Telegram 或 WhatsApp 发送一份短简报。每条故事附来源链接，确定性代码守卫按数值、单位、货币、人名、引文核对模型输出，不支持的句子被删除；支持简体中文与英文输出、RSS 与 git 存档、冻结输入重放评估，以及独立 CLI 事实核查功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 613 个已编目来源，默认约 407 个开启，支持自托管 RSSHub
- 确定性事实守卫按数值/单位/货币/人名/引文核对并剥离注入标记
- Agent Skill 文件适配 Claude Code、Codex 及 50+ Agent Skills 宿主
- 无需 API key 的 2 秒离线演示，验证全部 6 个守卫

## 适用场景

- 每天早晨在聊天频道收到一份带来源链接的短新闻简报
- 发布前核查 AI 摘要中的数字、人名与引文是否有出处
- 为自家 agent 流水线加入事实核查步骤
- 冻结某天输入后重放，量化提示词或模型改动的影响

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L29: FactPack is a self-hosted briefing agent that reads ~400 sources overnight across news, AI labs, Hacker News, GitHu
> L82:  🛡️ Deterministic fact guards Checks numbers by value, unit and currency, names and quotes against the sources, and

## 星数曲线

```mermaid
xychart-beta
    title "Horace-Maxwell/factpack 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 300
    line [18, 37, 56, 71, 94, 117, 123, 132, 149, 164, 186, 196, 219, 235, 246, 260, 275, 275]
```

2026-12-04 18 → 2026-12-23 275（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `28a5e879e05e` · [字段定义](../../DATASET.md)*
