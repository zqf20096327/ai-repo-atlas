# spcaeo/skald

⭐ 36 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/spcaeo/skald) · [官网](https://skaldanalytics.com) · 组织维护

**自托管网站访问日志分析工具：统计真人、AI 助手、爬虫与扫描器访问**

读取 Web 服务器自身访问日志的自托管分析工具，将每条请求归入真人、AI 助手、搜索引擎、爬虫扫描器、自有流量五组，覆盖 JavaScript 统计脚本看不到的流量。AI 请求按训练、实时问答、引用点击分类，并对照所有者公布的地址或 DNS 验证爬虫身份。每项数字由独立审计二次计数，不一致则当日数据不予展示。无 cookie、无第三方脚本；提供仪表盘、线索与收入归因、安全扫描分析和 MCP server。Elastic License 2.0 许可，另有托管 beta 版。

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

- 读取服务器访问日志，五分组覆盖全部请求（含 AI 助手与爬虫）
- 按用途分类 AI 请求：训练/实时问答/引用点击，并验证爬虫身份真伪
- 每项数字独立审计二次计数，不一致则当日数据 withhold
- 提供 MCP server 与 JSON API，可接入 AI agent

## 适用场景

- 统计 AI 助手与爬虫对网站的访问及其带来的流量与成本
- 无 cookie 环境下做自托管网站访问分析
- 从访问日志发现针对 .env、AI 凭据等的扫描行为
- 按来源追踪线索与收入转化

## 场景标签

`网络安全` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Web analytics from your server's own access log: the people, the AI assistants and the crawlers
> L43: Skald reads the one record that sees every visit: **your web server's access log.** Every request
> L176:  an MCP server for AI agents.

## 星数曲线

```mermaid
xychart-beta
    title "spcaeo/skald 星数(近 9 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 21 --> 37
    line [22, 26, 29, 30, 31, 33, 34, 36, 36]
```

2026-11-13 22 → 2026-12-12 36（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `21ca32fb7635` · [字段定义](../../DATASET.md)*
