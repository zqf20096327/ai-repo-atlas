# TaegyuJEONG/ftja

⭐ 22 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/TaegyuJEONG/ftja) · [官网](https://ftja.vercel.app) · 个人维护

**在 Claude Code 中运行的本地求职 agent：按你的标准筛选 LinkedIn 职位**

FTJA 是运行在用户自己的 Claude Code 会话中的求职 agent，无自有服务器与账号：先以纯代码按关键词/语言/排除词过滤公开 LinkedIn 职位（不登录），再由 agent 按用户编写的评分标准与个人资料逐条判断，每条结果附引用自职位描述的依据句，且代码会校验引用真实存在。用户可在 Web 视图标记结果，其理由会在下次运行时经确认后转化为评分规则修改。支持用自有 API key（多家供应商或本地 Ollama）替代 agent 子代理执行判断。当前为 Beta，支持 macOS/Windows，Linux 未支持；大型运行可能触发 Claude 会话用量上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三段式流水线：代码预过滤（免费确定性）→ agent 评分 → 引用校验
- 每条判断引用职位描述原文，且代码校验引用真实出现
- 评分规则完全由用户持有并可在 Web 视图或文本文件中编辑
- 可选自有 API key 判断，支持 Anthropic/OpenAI/DeepSeek/Gemini/Mistral/OpenRouter 及 OpenAI 兼容地址（含本地 Ollama）

## 适用场景

- 让 agent 按我的简历和标准筛选公开 LinkedIn 职位并给出理由
- 用本地 Ollama 或自有 key 控制判断环节的模型与费用
- macOS 上用 LaunchAgent 定时自动跑职位搜索

## 场景标签

 · 领域:求职/职业工具

## 证据(README 行号)

> L3: **Stop reading every job description yourself.** FTJA is a job-search agent
> L29: It is free and open source. There is no FTJA account and no FTJA server: it
> L24: 3. **Judges the rest against your rubric.** Your agent reads each remaining

## 星数曲线

```mermaid
xychart-beta
    title "TaegyuJEONG/ftja 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0c1e6059422e` · [字段定义](../../DATASET.md)*
