# ansvisor/ansvisor

⭐ 267 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ansvisor/ansvisor) · [官网](https://ansvisor.com) · 组织维护 · 中文 README

**面向营销团队的开源 AI 搜索可见度追踪平台**

追踪品牌在 ChatGPT、Gemini、Google AI Overviews 等 13+ AI 平台回答中的可见度、提及、引用与排名，将变化汇总为 Action Center 中的待办行动，并用 Content Agent 依品牌事实起草和修改页面。前端 Next.js、后端 Express，数据存于 Supabase，经 Cloro/Anakin 向各 AI 平台发起提问。MIT 许可可自托管，亦提供 Cloud 版与 MCP server 供 Claude/ChatGPT 等客户端读取数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 13+ AI 平台的每日品牌可见度、提及、引用与排名追踪
- Action Center 将可见度变化转为可批准的优先行动并度量效果
- Content Agent 依据 prompt、fan-out 查询与被引用页面起草内容
- MCP server 支持从 Claude/ChatGPT/Cursor 查询数据与创建草稿

## 适用场景

- 追踪品牌在 AI 搜索回答中的曝光与竞品份额
- 营销团队把 AI 可见度变化转成内容优化任务
- 通过 MCP 让代理定时读取可见度数据并起草页面

## 场景标签

`数据分析` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Track your AI visibility → discover growth opportunities → take action → keep improving your results.**
> L22: People now ask ChatGPT, Gemini and Google AI which product to buy. Ansvisor tracks how your brand shows up in those
> L212: **Backend** — Express, Vercel AI SDK, multi-provider AI (OpenAI, Anthropic, Google, Perplexity, Grok), Supabase, S

## 星数曲线

```mermaid
xychart-beta
    title "ansvisor/ansvisor 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 151 --> 277
    line [161, 234, 237, 238, 239, 241, 242, 243, 246, 247, 249, 250, 253, 258, 260, 262, 265, 266, 267, 267]
```

2026-11-07 161 → 2026-12-07 267（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `73a0e9b3876e` · [字段定义](../../DATASET.md)*
