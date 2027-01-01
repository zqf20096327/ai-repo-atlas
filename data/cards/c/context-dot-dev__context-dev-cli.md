# context-dot-dev/context-dev-cli

⭐ 16 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/context-dot-dev/context-dev-cli) · [官网](https://context.dev) · 组织维护

**面向终端与编码 agent 的网页抓取/搜索/截图 CLI**

终端与编码 agent 用的网页数据工具：提供 search（网页/新闻/学术/人物/企业索引）、scrape（输出 Markdown/HTML/截图/图片）、map、crawl、parse（本地 PDF/Office/图片转 Markdown，含 OCR）、answer（带来源的回答）、batches（最多 10 万 URL 批量任务）等命令，支持 --schema 按 JSON Schema 提取结构化字段和浏览器动作（点击/滚动）。匿名额度可免账号试用，登录后按 credit 计费；需 Node.js 20+ 或用原生安装器装二进制，支持 macOS/Linux/Windows。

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

- search/scrape/map/crawl/parse/answer/batches 命令覆盖网页检索到批量抓取
- 输出 LLM-ready Markdown 或 JSON，支持 JSON Schema 结构化抽取
- 浏览器动作（点击/滚动/等待）与 --swarm 多 agent 共享运行
- 匿名模式免账号可用，登录按 credit 计费并有 --dry-run 预估

## 适用场景

- 让编码 agent 在终端里检索网页并读取为 Markdown
- 把文档站爬取为 Markdown 供 RAG 使用
- 批量抓取大量 URL 并导出 JSONL 结果
- 本地 PDF/Office 文件转 Markdown（可 OCR）

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Search, read, and monitor the web from your terminal or coding agent.
> L132: Signed-in API requests include the CLI version, OS family, CPU architecture and, when detected, the active coding 

## 星数曲线

```mermaid
xychart-beta
    title "context-dot-dev/context-dev-cli 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 15, 16, 16]
```

2026-12-03 10 → 2027-01-01 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a41c9f1c8a9d` · [字段定义](../../DATASET.md)*
