# paulrobello/par_scrape

⭐ 219 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/paulrobello/par_scrape) · 个人维护

**给开发者的 AI 辅助网页抓取与结构化数据提取工具**

命令行网页抓取工具：用 Playwright 或 Selenium 取回页面，HTML 转为干净 Markdown，再按用户指定的字段构造 pydantic 模型交由 AI 提供方生成结构化输出，支持 JSON/Excel/CSV/Markdown 多种格式；也可不经 AI 仅抓取 Markdown。支持单页/单层/整域三种爬取模式，爬取状态存于 SQLite 可断点续爬，提供 --if-changed 增量抓取（内容未变则复用上次结果）与 --prune 内容裁剪以降低 token 成本。Markdown-only 输出无需 API key。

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

- Selenium/Playwright 抓取 + AI 字段提取，输出 JSON/Excel/CSV/Markdown
- 三种爬取模式，SQLite 持久化队列，支持断点续爬与 queue 管理命令
- --if-changed 基于 Markdown SHA-256 增量复用，--prune 裁剪样板内容降低 token 消耗
- 支持十余家 AI 提供方及 OpenAI 兼容端点，Markdown-only 模式无需 API key

## 适用场景

- 从产品/文档页面提取指定字段为结构化 JSON 或表格
- 整站爬取并批量提取，断点续爬与增量更新降低成本
- 仅抓取网页转为干净 Markdown 供后续处理

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: PAR Scrape is a versatile web scraping tool with options for Selenium or Playwright, featuring AI-powered data extr
> L21: - AI-powered data extraction and formatting
> L42:  - The markdown is sent to the AI provider with the pydantic model as the required output

## 星数曲线

```mermaid
xychart-beta
    title "paulrobello/par_scrape 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-23"]
    y-axis "stars" 217 --> 220
    line [218, 219, 219]
```

2026-11-24 218 → 2026-12-23 219（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cf978bdbab44` · [字段定义](../../DATASET.md)*
