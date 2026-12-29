# colorful-tones/wp-trend-watcher

⭐ 15 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/colorful-tones/wp-trend-watcher) · [官网](https://colorful-tones.github.io/wp-trend-watcher/) · 组织维护

**给 WordPress 开发者的 AI 周报工作流：RSS 采集+本地 LLM 摘要+人工审核**

面向自由职业与机构 WordPress 开发者的开源工作流：通过 pnpm 脚本从配置的 RSS 源采集文章存为 JSON，调用本地 LLM（LM Studio/Ollama/OpenAI 兼容端点）生成摘要并合成周报，输出 Markdown 与 HTML，经人工审核页确认后自动生成 SEO 描述，发布到 GitHub Pages 并重建 RSS 订阅源。强调人工审核原则，LLM 不可用时的保存流程仍可完成并回退到通用描述。要求 Node.js 24、pnpm 11 与类 Unix 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pnpm weekly 单命令串联 doctor/collect/summarize/review 并启动本地审核服务器
- 本地 LLM 摘要，支持 LM Studio、Ollama 与任意 OpenAI 兼容端点
- 人工审核页保存后由 LLM 生成 SEO 描述，生成失败有安全回退
- 报告发布到 GitHub Pages 并自动重建 feed.xml RSS 源

## 适用场景

- 每周追踪 WordPress 生态更新而不必逐篇阅读 Make 博客
- 在个人或代理机构内维护一份可订阅的 WordPress 周报
- 用本地模型做摘要以控制 API 成本

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L25: - **A local LLM provider** for summarization: LM Studio, Ollama, or any OpenAI-compatible endpoint. Collection, doc
> L42: pnpm collect         # Fetch RSS feeds from the configured sources (7 in `sources.example.yaml`: 4 Tier 1 + 3 Tier 
> L43: pnpm summarize       # Fetch article content, generate summaries, synthesize the weekly report, and build HTML + in

## 星数曲线

```mermaid
xychart-beta
    title "colorful-tones/wp-trend-watcher 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8411f8fe47bc` · [字段定义](../../DATASET.md)*
