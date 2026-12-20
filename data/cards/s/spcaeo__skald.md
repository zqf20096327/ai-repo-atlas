# spcaeo/skald

⭐ 36 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/spcaeo/skald) · [官网](https://skaldanalytics.com) · 组织维护

**自托管网站分析工具：从服务器日志读取人类与 AI 访客**

自托管的 Google Analytics 替代品，直接读取 Web 服务器访问日志，把每次请求归入人类、AI 助手、搜索引擎、机器人/扫描器、自有流量五组，覆盖 JavaScript 统计工具看不到的 AI 助手抓取与爬虫。核心机制包括：按用途细分 AI 请求（训练/实时问答/引用点击）、通过发布地址或 DNS 反查爬虫真伪、独立解析器对每个数字二次核对（不一致则该日不予呈现）。提供线索与收入归因、安全扫描分析、MCP 服务器供 AI agent 接入。限制：不拦截流量、非 WAF，只能看到访问日志记录的内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取服务器访问日志，五分组完整覆盖全部请求
- AI 爬虫身份经发布地址或 DNS 反查，伪造者单独归档
- 独立审计对每个数字二次核对，不一致的日子不予呈现
- 无 cookie、无浏览器端脚本，数据留在自有服务器

## 适用场景

- 了解 AI 助手（GPTBot、ClaudeBot 等）抓取本站页面的频率与内容
- 追踪来自 ChatGPT/Perplexity 答案链接的访客与转化
- 从日志发现针对 .env、AI 凭据文件的扫描探测
- 无 cookie 方案下的网站流量与线索归因分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8:  Web analytics from your server's own access log: the people, the AI assistants and the crawlers
> L43: Skald reads the one record that sees every visit: **your web server's access log.** Every request
> L176:  an MCP server for AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "spcaeo/skald 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-20"]
    y-axis "stars" 21 --> 37
    line [22, 26, 29, 30, 31, 33, 34, 36, 36]
```

2026-11-21 22 → 2026-12-20 36（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `496bda0ed826` · [字段定义](../../DATASET.md)*
