# metawhisp/amazing-seo-skill

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/metawhisp/amazing-seo-skill) · [官网](https://github.com/metawhisp/amazing-seo-skill) · 个人维护

**面向网站运营者的 Claude Code SEO/AEO/GEO 审计技能包**

以 Claude Code 技能形式分发的站点审计工具集：覆盖传统 SEO（爬取、Schema.org 校验、真实浏览器 Core Web Vitals、内链图、hreflang、死链、重定向链）、AI 可见性（记录 ChatGPT/Claude/Perplexity/Gemini/Grok 是否在回答中引用目标站点）、llms.txt 与 AI 爬虫可达性检查、以及增长机会分析。采用 4 层数据模型：Claude 推理、约 29 个确定性 Python 检查脚本、本地 CLI 引擎、外部 API（Ahrefs/GSC），每条结论带置信标签；支持轻量模式（纯推理）与完整模式（需配置各提供商 API key）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 项审计检查分为 L0-L4 四层数据模型，每条发现带 Confirmed/Likely/Hypothesis 置信标签
- 通过各提供商 web-search API 逐条记录 AI 回答引用的来源域名，失败调用报错而非误判为未引用
- 真实浏览器 Core Web Vitals、内链真孤页检测、24+ CMS/框架识别
- 6 类行业模板与基于 SQLite 的审计历史与分数趋势

## 适用场景

- 新站点上线前或改版后做一次全面 SEO 审计
- 检查自己的域名是否被 ChatGPT/Perplexity 等引用
- 迁移 CMS 或改模板时的 Schema 标记核对
- 为内容策略做竞品关键词差距分析

## 场景标签

 · 领域:网站运营/SEO 工具

## 证据(README 行号)

> L93: |L1|Python scripts (~29 deterministic checkers)|Reproducible verdicts on robots, sitemap, redirects, security heade
> L106: git clone https://github.com/metawhisp/amazing-seo-skill.git \

## 星数曲线

```mermaid
xychart-beta
    title "metawhisp/amazing-seo-skill 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-20", "2026-12-31"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-02 15 → 2026-12-31 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a1e5b10490e7` · [字段定义](../../DATASET.md)*
