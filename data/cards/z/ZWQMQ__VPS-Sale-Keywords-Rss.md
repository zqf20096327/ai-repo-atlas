# ZWQMQ/VPS-Sale-Keywords-Rss

⭐ 3 · Python · 推送 2026-12-23 · [GitHub](https://github.com/ZWQMQ/VPS-Sale-Keywords-Rss) · 个人维护 · 中文 README

**监控 VPS 交易帖 RSS，命中关键词推送 Telegram 并附 AI 行情分析**

面向 VPS/主机买家的交易信息监控工具：聚合 NodeSeek、SB.SB、V2EX、LowEndTalk、NodeLoc 五个交易区源，按关键词（支持正则、按源限定）与黑名单过滤，命中后推送 Telegram（可选企业微信 webhook）。AI 部分为可选的两段式行情分析：站内搜索同款比价、识别标题加价与节日促销日期、维护 feed_items 历史库供后续比价。通过环境变量配置 OpenAI 兼容接口，提供 release 源码包部署方式，推送带重试与单轮上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五源统一锁定交易分区，非交易条目直接丢弃
- 关键词过滤支持按源限定、正则、不区分大小写，黑名单优先
- AI 两段分析：行情搜索回退链 NodeSeek→LowEndTalk→本地历史库
- 标题加价（+200/溢价200）与节日日期推算到期日的解析规则

## 适用场景

- 蹲守 NodeSeek/LowEndTalk 的低价 VPS 交易帖
- 按品牌关键词（绿云、搬瓦工等）监控上新
- 让 AI 分析帖子行情并推算剩余价值

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: 多源 RSS 关键词监控 + AI 行情分析工具。 VPS / 主机交易帖，命中关键词后推送 Telegram，可选企业微信 webhook。
> L21: - AI 两段分析：概况 / 行情

## 星数曲线

```mermaid
xychart-beta
    title "ZWQMQ/VPS-Sale-Keywords-Rss 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `4e120f95496f` · [字段定义](../../DATASET.md)*
