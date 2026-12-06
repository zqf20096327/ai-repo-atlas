# Horace-Maxwell/factpack

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Horace-Maxwell/factpack) · [官网](https://horace-maxwell.github.io/factpack/) · 个人维护 · 中文 README

**个人每日新闻简报助手：夜间读源、生成带出处核查的短简报**

自托管的新闻简报 agent：夜间抓取 627 个目录化来源（新闻、AI 实验室、Hacker News、GitHub、arXiv、市场），经 LLM 分诊与主编选稿，每天早上向 Discord、Telegram 或 WhatsApp 发送一条带来源链接的短简报。数字按值与引文逐句对照来源核查，无出处的句子被剪除；配额、去重与多样性由确定性代码强制执行。发布基线指标：必报事件召回 64.7%，无支撑事实句 4.9%。以 Python 包形式提供，支持 Claude Code 等代理技能接入。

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

- 627 个来源目录化，跨日去重与冻结输入可回放评测
- 确定性事实守卫：数字按值核对、引文溯源、剥离标记防提示注入
- 离线 2 秒演示，无需 API key
- Agent Skill 文件兼容 Claude Code、Codex 等 50+ 宿主

## 适用场景

- 每天早上在聊天渠道收到一条可核查来源的新闻简报
- 发布前核查 AI 摘要中的数字与引文是否有出处
- 为 agent 流程增加事实核查步骤
- 回放冻结日期评测提示词或模型改动的影响

## 场景标签

`AI 助手` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L29: FactPack is a self-hosted briefing agent that reads ~400 sources overnight across news, AI labs, Hacker News, GitHu
> L66: |**Selection**|one prompt|LLM triage → LLM editor-in-chief → quotas, diversity and dedup enforced in code|
> L212:  Pipeline: collect (627 sources, freshness and cross-day dedup, frozen daily pool) → select (clustering, LLM triag

## 星数曲线

```mermaid
xychart-beta
    title "Horace-Maxwell/factpack 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 15 --> 59
    line [18, 37, 56]
```

2026-12-04 18 → 2026-12-06 56（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5b2019e2931e` · [字段定义](../../DATASET.md)*
