# yaoleifly/geministocks

⭐ 29 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yaoleifly/geministocks) · [官网](https://monk.party/invest/) · 个人维护 · 中文 README

**投资者用自有 AI 模型把财经新闻转成结构化分析报告**

客户端优先的 React SPA 投资研究工具：输入主题、新闻或链接，三段并行分析生成含投资吸引力评分与信息差评分的多维报告。采用 BYOM 模式，支持 OpenRouter、DeepSeek、MiniMax、Ollama 及任意 OpenAI 兼容端点，并可自动探测本机 9Router/Claude Code/Codex CLI；API Key 仅存浏览器 localStorage，Serverless 函数只做 CORS 转发。可选接入 Exa/AnySearch 实时检索，聚合五个新闻源，支持历史复盘、Markdown 导出与 Vercel/Cloudflare 部署。需 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三段并行分析生成报告，含投资吸引力与信息差双评分
- BYOM：OpenRouter/DeepSeek/MiniMax/Ollama/任意 OpenAI 兼容端点，自动探测本机 CLI
- API Key 仅存浏览器 localStorage，服务端不存储密钥
- 历史保存、双评分对比与一键重新分析

## 适用场景

- 把一条财经新闻挖成多维分析报告
- 对比同一消息在不同时间的评分变化做复盘
- 用本地模型在浏览器内完成分析，不上传密钥

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: AI-powered investment research tool. Turn any financial news or topic into a structured, multi-dimensional analysis 
> L19: - **Bring Your Own Model (BYOM)**
> L45: Key principle: the app is **client-first**. Serverless functions only act as CORS-bypassing pass-throughs; user API

## 星数曲线

```mermaid
xychart-beta
    title "yaoleifly/geministocks 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 23 --> 30
    line [24, 25, 26, 27, 28, 29, 29]
```

2026-12-02 24 → 2026-12-31 29（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0a01052940e` · [字段定义](../../DATASET.md)*
