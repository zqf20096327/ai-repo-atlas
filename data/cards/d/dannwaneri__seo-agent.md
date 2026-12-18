# dannwaneri/seo-agent

⭐ 60 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dannwaneri/seo-agent) · 个人维护

**本地运行的 SEO 审计 agent：真实浏览器检查与多引擎 AI 引用追踪**

基于 Python、Browser Use 与 Claude API 的本地 SEO 审计工具：用 Playwright 驱动真实 Chromium 浏览器访问页面，提取 title/H1/canonical 等信号，异步检测死链、评分外链、解析 Search Console 导出找 quick wins、映射内链聚类，并通过 SearchApi 查询 Claude/ChatGPT/Gemini/Perplexity/Bing Copilot 五个引擎检查域名是否被引用。结果增量写入 JSON，中断可续跑，支持多项目隔离与分成本级路由。核心审计与 agent-audit 模块需 ANTHROPIC_API_KEY，SERP 与多引擎可见性检查需 SEARCHAPI_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实 Chromium 浏览器访问页面，增量写 report.json，中断可续跑
- llm-visibility 模块查询五个 AI 引擎并输出每引擎可见性分与引用矩阵
- 外链三轴评分（相关性50%/流量30%/垃圾分-20%）与五档分级
- agent-audit 模式由 Claude 运行最多 8 轮工具调用循环，可用 Sentry 追踪

## 适用场景

- 批量审计自己网站的页面 SEO 信号与死链
- 检查域名在 ChatGPT/Gemini/Perplexity 等引擎回答中是否被引用
- 从 Search Console 导出中找出内耗查询与低 CTR 机会词
- 评估外链域名清单的质量分级

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A local SEO co-pilot built with Python, Browser Use, and the Claude API. Visits real pages in a visible browser wind
> L44: - `llm-visibility` — query Claude, ChatGPT, Gemini, Perplexity, and Bing Copilot with your target queries and check
> L49: - Anthropic Claude API — structured SEO signal extraction (Haiku for modules, Sonnet for core)

## 星数曲线

```mermaid
xychart-beta
    title "dannwaneri/seo-agent 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-18"]
    y-axis "stars" 58 --> 61
    line [59, 60, 60]
```

2026-11-19 59 → 2026-12-18 60（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5966bfc6c0ad` · [字段定义](../../DATASET.md)*
