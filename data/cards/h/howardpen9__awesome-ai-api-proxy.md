# howardpen9/awesome-ai-api-proxy

⭐ 151 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/howardpen9/awesome-ai-api-proxy) · 个人维护 · 中文 README

**面向中国等地开发者的 AI API 中转站与 LLM 网关清单**

以 awesome list 形式编目 AI API relay（中转站）与 LLM 网关生态：收录中国/亚太中转站与全球聚合器表格，条目含支付方式、信任状态标记（active/unverified/reverse 等）与安全旗标；提供每周刷新的 7 个抓取器、约 3000 条规范化价格记录及含 source_url 与 captured_at 的溯源数据，供 AI agent 通过 JSON、MCP、LangChain、function-calling 等方式读取。另设自托管网关章节。明确声明收录不构成背书。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个中转站抓取器每周刷新，约 3000 条规范化价格记录
- 每条价格记录带 source_url/captured_at/method 溯源字段
- 信任分级体系：状态、最后核验日期、公司实体与安全旗标（reverse/no-entity/ran-away 等）
- 面向 agent 的三种数据消费方式：原始 JSON、MCP、OpenAI function-calling

## 适用场景

- 为需要 Alipay/WeChat 支付渠道的团队查找可用的 API 中转站
- 让 AI agent 读取机器可读的价格 JSON 做成本比较
- 在受限地区（俄罗斯/中东等）查找可接入的模型 API 通道
- 评估中转站可信度时查阅信任旗标与核验日期

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: Awesome AI API Proxy — a curated map of AI API relay stations (中轉站), LLM gateways, and OpenAI / Anthropic Claude / G
> L16: **What's inside:** 7 relay fetchers refreshed weekly, ~3000 normalized price records, 6 canonical models on a cost-
> L27: > **An AI API relay (中轉站) is a forwarding endpoint that sits between your

## 星数曲线

```mermaid
xychart-beta
    title "howardpen9/awesome-ai-api-proxy 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 109 --> 154
    line [112, 118, 122, 123, 124, 126, 129, 132, 133, 134, 137, 138, 139, 140, 142, 145, 148, 150, 151, 151]
```

2026-11-24 112 → 2026-12-23 151（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `368adbd5b926` · [字段定义](../../DATASET.md)*
