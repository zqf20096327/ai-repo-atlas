# KJAI123/tokenmost

⭐ 4 · HTML · 推送 2026-12-10 · [GitHub](https://github.com/KJAI123/tokenmost) · [官网](https://tokenmost.com) · 个人维护 · 中文 README

**为开发者聚合各平台大模型免费额度与折扣码情报**

静态站点形态的信息聚合站：汇总智谱、DeepSeek、Kimi、通义、豆包、OpenAI、Gemini、Groq 等平台的免费额度、折扣码与试用活动，每条标注来源与核实日期，过期自动标失效。数据层为 sites.json/deals.json/prices.json 等结构化文件，开源数据可被直接引用；运营依赖 GitHub Actions 定时抓源（结构化 API、页面哈希监控、RSS 过滤）加每日人工复核队列。提供额度比价计算器、收益总账面板、一键接入代码生成（cURL/Python/Node/客户端配置）与可选 FastAPI 后端的折扣码众包托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- deals.json 开源数据可被外部直接引用，带验证时间戳与自动失效机制
- GitHub Actions 每日两次抓源：API/页面哈希监控/RSS 过滤，两次观测确认制防误报
- 一键生成各平台 API 接入代码与 Cherry Studio/ChatBox/Cline 等客户端配置
- 账号额度直连查询（OpenRouter/DeepSeek/硅基流动/Kimi），Key 仅存本地 localStorage

## 适用场景

- 找某家模型平台当前可领的免费额度或代金券
- 对比各平台每百万 token 价格，估算预算能买到多少 tokens
- 生成一段可直接跑通的模型 API 调用配置

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # TokenMost — AI 大模型免费额度与折扣码情报站
> L5: > 聚合智谱、DeepSeek、Kimi、通义、豆包、OpenAI、Gemini、Groq 等平台的免费额度、折扣码与试用活动。每条情报标注来源链接与核实日期，过期自动下架。站点提供一键接入代码生成、额度比价计算器与本地账号托管。
> L16: ## 三层信息结构

## 星数曲线

```mermaid
xychart-beta
    title "KJAI123/tokenmost 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `06f756cbee75` · [字段定义](../../DATASET.md)*
