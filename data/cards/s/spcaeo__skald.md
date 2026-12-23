# spcaeo/skald

⭐ 36 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/spcaeo/skald) · [官网](https://skaldanalytics.com) · 组织维护

**自托管网站分析：从服务器访问日志统计真人、AI 助手与爬虫流量**

读取 Web 服务器访问日志的网站分析工具，将每个请求归入真人、AI 助手、搜索引擎、爬虫/扫描器、自有流量五组，五组相加等于日志；AI 助手按用途细分（训练/实时回答/引用点击），并用爬虫所有者公布的地址或 DNS 校验身份。另一独立解析器对每个数字重复计数，不一致即扣留该日。提供线索与收入归因、实时面板、安全扫描分析、JSON API 与 MCP 服务器。Python 3.11+，Elastic License 2.0，可自托管或使用 beta 托管版。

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

- 从访问日志统计 JavaScript 统计工具看不到的 AI 助手与爬虫流量
- 独立解析器对每个数字重复计数，不一致时扣留数据
- 用所有者公布地址/DNS 校验爬虫身份，假冒爬虫单独归类
- 提供 JSON API 与面向 AI agent 的 MCP 服务器

## 适用场景

- 统计 AI 助手（GPTBot、ClaudeBot 等）抓取我网站的流量与成本
- 识别混入 Direct 来源的 AI 引流点击
- 从访问日志排查针对 AI 凭据与 .env 文件的扫描行为
- 无 cookie、无第三方脚本的自托管网站分析

## 场景标签

 · 领域:Web 分析/日志分析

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `ac33249e57b6` · [字段定义](../../DATASET.md)*
