# semihbugrasezer/seerxo

⭐ 31 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/semihbugrasezer/seerxo) · [官网](https://www.seerxo.com) · 组织维护

**面向 Etsy 卖家的 listing 生成与审计 CLI/MCP 工具**

为 Etsy 卖家生成完整 listing：前置关键词标题（含 A/B 变体）、hook-first 描述、13 个合规标签与属性字段，输出可直接粘贴到 Etsy。同一账号跨 CLI、Claude Desktop（MCP）、Claude Code skill 与 Web 应用四个渠道共享积分池。已有 listing 可通过 analyze（带来源的就绪度发现）、optimize（改写前后评分对比）与 keywords（Etsy autosuggest 关键词排名）继续改进，支持 txt/CSV 批量处理。AI 动作按积分计费：免费 5 次/月，Premium 最高 300 次/月。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次生成标题、描述、13 标签与属性，默认符合 Etsy 字段规则（标题≤140 字符、标签≤20 字符等）
- CLI / Claude Desktop MCP / Claude Code skill / Web 应用四渠道共享同一积分池
- analyze、optimize、keywords 对已有 listing 做评分、改写与关键词挖掘
- 支持 txt/CSV 批量生成，中途停止重跑不重复扣费

## 适用场景

- 新品上架时一键生成符合 Etsy 规则的标题、描述与标签
- 对已有 listing 做就绪度审计并按建议改写
- 从 Etsy autosuggest 挖掘排名关键词
- 批量处理多个产品的 listing 生成

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: Front-loaded SEO title (+ A/B variants) · hook-first description · all **13 tags** ·
> L15: Then keep improving: **score**, **fix**, and **keyword-mine** existing listings from the same CLI, MCP server, and 
> L46: |🤖 **Claude Desktop (MCP)**|"Generate a listing" mid-conversation|Setup ↓|

## 星数曲线

```mermaid
xychart-beta
    title "semihbugrasezer/seerxo 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-28 31 → 2026-12-31 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `05a605b847e4` · [字段定义](../../DATASET.md)*
