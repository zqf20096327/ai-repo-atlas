# babarot/oksskolten

⭐ 521 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/babarot/oksskolten) · [官网](https://oksskolten.com) · 个人维护

**自托管 AI RSS 阅读器：默认全文抓取+AI 摘要翻译**

自托管 RSS 阅读器，默认抓取每篇文章原文并用 Mozilla Readability 加约 500 条噪声清除规则提取全文、转为 Markdown 存储，由此支撑 AI 摘要/翻译（走 Anthropic/Gemini/OpenAI，SSE 流式）、基于 Meilisearch 的全文检索与站内阅读。抓取层提供自适应调度、ETag/内容哈希去重、指数退避；支持 RSS Bridge、FlareSolverr 反爬、PWA 离线阅读、Passkey/GitHub OAuth 登录。单 Docker 容器部署，AGPL-3.0，不适用 serverless/边缘运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每篇文章默认全文提取（Readability + ~500 清洗规则）并转 Markdown
- 内置 AI 摘要与翻译（Anthropic/Gemini/OpenAI，SSE 流式输出）
- MCP server：Claude Code 等 MCP 客户端可检索、摘要、查询文章库
- 三层变更检测与自适应调度（15min–4h）+ 去重与退避

## 适用场景

- 自托管聚合订阅源并在应用内读全文
- 对订阅文章按需做 AI 摘要与翻译
- 通过 Claude/ MCP 客户端对话式查询文章库
- 家庭 NAS 或树莓派上单容器部署阅读器

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  Oksskolten (pronounced "ooks-SKOL-ten") — every article, full text, by default.
> L30: - **AI Summarization & Translation** — On-demand article processing via Anthropic, Gemini, or OpenAI with SSE strea
> L29: - **Full-Text Extraction** — Every article is fetched from its source and processed through Readability + 500 noise

## 星数曲线

```mermaid
xychart-beta
    title "babarot/oksskolten 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 508 --> 522
    line [509, 510, 512, 514, 515, 518, 519, 520, 521, 521]
```

2026-11-21 509 → 2026-12-20 521（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `382f9769ce81` · [字段定义](../../DATASET.md)*
