# foodaka/openllmrank

⭐ 11 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/foodaka/openllmrank) · [官网](https://openllmrank.io) · 个人维护

**CLI 工具：测量各大 AI 引擎对品牌的引用与竞品差距**

Bun workspace monorepo，核心是发布到 npm 的 MIT 开源 CLI：通过 OpenAI、Anthropic、Gemini、Perplexity、Grok 的 API 运行带出处的提示词，统计各引擎对用户品牌与竞争对手的引用情况，生成 HTML 差距报告；用户自带 API key。另有付费托管版 openllmrank.io 供免安装生成报告，并提供可在 Claude Code 等 agent 中安装的 MCP 插件，用于检查 AI 爬虫访问与运行可见性审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 跨五家 AI 引擎 API 运行带出处的提示词并统计品牌引用
- 生成 HTML 差距报告（gap report）
- 提供托管版 openllmrank.io 一键生成报告
- 内置 MCP server 与技能包，可在 agent 中安装运行可见性审计

## 适用场景

- 监测我的品牌在 AI 搜索/问答引擎中的被引用情况
- 对比品牌与竞品在 AI 引擎回答中的可见度差距
- 让我的 Claude Code agent 直接跑品牌可见性审计

## 场景标签

 · 领域:营销/SEO 分析工具

## 证据(README 行号)

> L13: |`openllmrank`|`packages/cli`|The open-source CLI. Tracks brand visibility across grounded OpenAI, Anthropic, Gemin
> L31: The OpenLLMRank plugin bundles the hosted MCP server with skills for checking AI crawler access, running a visibili

## 星数曲线

```mermaid
xychart-beta
    title "foodaka/openllmrank 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-24"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-12 11 → 2026-12-24 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e45b00af8306` · [字段定义](../../DATASET.md)*
