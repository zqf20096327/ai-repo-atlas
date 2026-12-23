# spcaeo/skald

⭐ 36 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/spcaeo/skald) · [官网](https://skaldanalytics.com) · 组织维护

**自托管网站访问日志分析工具：统计真人、AI 助手与爬虫流量**

读取 web 服务器访问日志的自托管分析工具，将每个请求归入真人、AI 助手、搜索引擎、爬虫/扫描器、自有流量五组，覆盖 JavaScript 统计脚本看不到的 AI 助手抓取与爬虫访问；对爬虫身份做 DNS/发布地址核验，每个数字由独立审计重算，不一致则当天数据不予展示。无 cookie、无第三方脚本。带线索/收入归因、安全扫描分析、JSON API 与 MCP server。Python 3.11+、Elastic License 2.0，另有 hosted beta 商业服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将访问日志请求五分类，AI 助手按训练/问答/点击引用细分
- 爬虫身份对 Google/OpenAI/Perplexity 等官方地址或 DNS 核验，伪造单独标记
- 每个数字由独立解析器重算审计，不一致则当天数据不展示
- 提供 JSON API 与面向 AI agent 的 MCP server

## 适用场景

- 统计 AI 助手（GPTBot、ClaudeBot 等）抓取本站页面的频率与成本
- 识别混入 Direct 来源的 AI 回答引流点击
- 从访问日志发现针对 .env、AI 凭据的扫描探测
- 无 cookie 条件下做线索与收入归因分析

## 场景标签

 · 领域:网站分析/日志分析

## 证据(README 行号)

> L8:  Web analytics from your server's own access log: the people, the AI assistants and the crawlers
> L43: Skald reads the one record that sees every visit: **your web server's access log.** Every request
> L176:  an MCP server for AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "spcaeo/skald 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-23"]
    y-axis "stars" 21 --> 37
    line [22, 26, 29, 30, 31, 33, 34, 36, 36]
```

2026-11-24 22 → 2026-12-23 36（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `064e6b4e172a` · [字段定义](../../DATASET.md)*
