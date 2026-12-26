# dalroot/agentic-seo

⭐ 30 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dalroot/agentic-seo) · [官网](https://dalroot.github.io/agentic-seo/) · 个人维护

**AI 编码助手的 SEO 技能包：确定性审计网站 SEO 与 GEO**

以 AI 编码助手技能形式分发的 SEO 审计工具：对任意 URL 运行确定性 HTTP 探测，诊断技术 SEO（状态码、重定向、robots.txt、安全头）、评估 Core Web Vitals、校验 Schema.org JSON-LD、审计 GEO/AEO（llms.txt、AI bot 权限）并同步 Google Search Console。提供 16 个子技能、10 个 agent、89 个脚本；输出 HTML 报告、行动清单与 JSON 结果。支持 npx 直接执行、pip 安装与 Docker 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个子技能与 10 个 specialist agent，覆盖技术/内容/链接/国际化等审计维度
- 100% 确定性代码审计，不依赖 LLM 生成结论
- GEO/AEO 审计：校验 llms.txt、AI bot 权限、结构化答案块
- 一键脚本自动安装到 7 种 AI 编码助手（Cursor、Claude Code 等）

## 适用场景

- 上线前对网站跑一次 360° SEO 技术审计
- 让 Cursor/Claude Code 中的 agent 按 SEO 规范审查页面
- 在 CI/CD 中以 JSON 输出做 SEO 断言与自动化
- 优化站点以被 ChatGPT Search、Perplexity 等 AI 搜索引用

## 场景标签

 · 领域:营销/网站运维工具

## 证据(README 行号)

> L67: Agentic SEO runs as a native skill across all modern AI coding assistants and IDEs:
> L132: - Specialized sub-skills: `16`

## 星数曲线

```mermaid
xychart-beta
    title "dalroot/agentic-seo 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 29, 30, 30]
```

2026-11-27 26 → 2026-12-26 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d91623f44a60` · [字段定义](../../DATASET.md)*
