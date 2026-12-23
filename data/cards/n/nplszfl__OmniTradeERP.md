# nplszfl/OmniTradeERP

⭐ 157 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nplszfl/OmniTradeERP) · [官网](https://github.com/nplszfl/OmniTradeERP/blob/master/docs/Home.md) · 个人维护 · 中文 README

**跨境电商卖家的开源智能 ERP：订单同步与 AI 定价/客服**

基于 Java 21 + Spring Cloud + Vue 3 的跨境电商 ERP，采用 Nacos/Sentinel/Gateway 微服务架构，提供数据看板、订单管理、商品管理等功能。AI 部分包括：基于 RAG 知识库 + LLM（DeepSeek/OpenAI API Key）的多语言 AI 客服、竞品价格监控的智能定价、AI 产品描述生成、订单异常检测与选品推荐。订单同步已接 Amazon（SP-API）与 Shopee，eBay/Lazada 等明确标注未实现。Docker Compose 一键启动，README 中多项效益数字标注为尚未在生产环境验证的目标值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Amazon SP-API 与 Shopee Open API 订单同步，未接平台调用时明确抛异常
- AI 客服：RAG 知识库 + LLM，支持中/英/日/韩/泰多语言，流式输出
- 智能定价：抓取 Amazon/eBay/Shopee/Lazada 竞品价格，支持手动/自动模式
- 库存预测为启发式算法（移动平均+趋势+季节性因子），模块内无 ML 依赖

## 适用场景

- 统一管理 Amazon/Shopee 多平台订单与商品
- 自动监控竞品价格并计算建议售价
- 用 AI 客服多语言自动回复买家咨询
- Docker Compose 快速部署一套自用 ERP

## 场景标签

`RAG` `聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L51: |🏪 **多平台切换太麻烦**|Amazon、Shopee 已真实对接；竞品价格覆盖 Amazon/eBay/Shopee/Lazada|
> L105: - ✅ RAG知识库 + LLM（DeepSeek/OpenAI）
> L170: ### 方式1：Docker Compose（推荐 ⭐）

## 星数曲线

```mermaid
xychart-beta
    title "nplszfl/OmniTradeERP 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 131 --> 159
    line [133, 135, 137, 138, 140, 141, 140, 141, 143, 144, 148, 149, 150, 152, 153, 155, 156, 157, 157]
```

2026-11-24 133 → 2026-12-23 157（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a04f71d92c70` · [字段定义](../../DATASET.md)*
