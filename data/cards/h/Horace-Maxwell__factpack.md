# Horace-Maxwell/factpack

⭐ 275 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Horace-Maxwell/factpack) · [官网](https://horace-maxwell.github.io/factpack/) · 个人维护 · 中文 README

**自托管个人每日新闻简报助手，带事实核查守卫**

自托管的消息简报 agent：夜间读取约 400 个新闻、AI 实验室、Hacker News、GitHub、arXiv 与市场信息源，经 LLM 分诊与主编筛选后，每天向 Discord、Telegram 或 WhatsApp 发送一份附来源链接的简报。核心机制是确定性事实守卫：用代码而非模型逐句核对数字、人名、引文是否见于来源，并剥离标记防提示注入；支持离线演示、任意文本核查 CLI、冻结输入回放评测。运行需 DeepSeek 或 OpenAI 兼容 API key，日成本宣称低于 1 美元，支持 Docker Compose 部署。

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

- 确定性事实守卫：按数值/单位/币种核对数字、核对姓名引文，不实句子被剪除
- 627 个信息源编目，支持自托管 RSSHub 扩展
- Agent Skill 文件可装入 Claude Code、Codex 等 50+ 宿主
- 冻结输入回放评测：可对比提示词或模型变更后的召回与盲 A/B

## 适用场景

- 每天早上在聊天渠道收到一份可核验来源的新闻简报
- 发布前核查 AI 摘要中的数字与引文是否有出处
- 给自己的 agent 增加一道事实核查步骤
- 变更提示词或模型后回放历史数据量化效果

## 场景标签

`AI 助手` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L29: FactPack is a self-hosted briefing agent that reads ~400 sources overnight across news, AI labs, Hacker News, GitHu
> L66: |**Selection**|one prompt|LLM triage → LLM editor-in-chief → quotas, diversity and dedup enforced in code|
> L82:  🛡️ Deterministic fact guards Checks numbers by value, unit and currency, names and quotes against the sources, and

## 星数曲线

```mermaid
xychart-beta
    title "Horace-Maxwell/factpack 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 300
    line [18, 37, 56, 71, 94, 117, 123, 132, 149, 164, 186, 196, 219, 235, 246, 260, 275]
```

2026-12-04 18 → 2026-12-22 275（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1b4d1d24fc2d` · [字段定义](../../DATASET.md)*
