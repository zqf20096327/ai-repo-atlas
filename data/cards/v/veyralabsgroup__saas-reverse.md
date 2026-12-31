# veyralabsgroup/saas-reverse

⭐ 10 · TypeScript · 推送 2026-06-08 · [GitHub](https://github.com/veyralabsgroup/saas-reverse) · 组织维护

**输入 SaaS 域名生成重建蓝图与提示词的开发者工具**

提供网页应用与 Claude Code skill 两种形态：输入一个域名，抓取 HTML、响应头、招聘信息、HackerNews 与 Reddit 等多源信号，用 Groq 托管的 Llama 3.3 70B 生成功能地图、商业模式、技术栈检测、护城河分析、流失风险、构建复杂度估算，并输出一段可直接粘贴到 Claude Code 或 Cursor 的构建提示词。本地以 Next.js 运行，需配置 GROQ_API_KEY；skill 部分依赖 Python（Scrapling、DDGS）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入域名生成功能地图、商业模式与护城河分析等蓝图内容
- 从 HTML 模式、响应头与招聘信息推断真实技术栈
- 输出可直接粘贴到 Claude Code 或 Cursor 的构建提示词
- skill 用 Python（Scrapling + DDGS）做多源情报抓取

## 适用场景

- 想重建某 SaaS 前先获取其功能与技术栈分析
- 为创业点子生成差异化和 MVP 工作量估算
- 在 Claude Code 中直接对一个域名运行逆向分析

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: Enter a domain. Get moat analysis, churn vectors, real tech stack (from job listings + HTML), upgrade gate mechanics
> L55: The skill uses Python (Scrapling + DDGS) for multi-source intelligence: live scraping, HackerNews discussions, Redd
> L67: - Groq SDK — Llama 3.3 70B for analysis

## 星数曲线

```mermaid
xychart-beta
    title "veyralabsgroup/saas-reverse 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8ac3ed639776` · [字段定义](../../DATASET.md)*
