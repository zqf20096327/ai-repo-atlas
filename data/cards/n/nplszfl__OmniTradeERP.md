# nplszfl/OmniTradeERP

⭐ 159 · Java · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nplszfl/OmniTradeERP) · [官网](https://github.com/nplszfl/OmniTradeERP/blob/master/docs/Home.md) · 个人维护 · 中文 README

**面向跨境电商卖家的开源智能ERP：订单同步+AI定价/客服/预测**

基于 Java 21 + Spring Cloud + Vue 3 的跨境电商 ERP 微服务系统，功能包括订单管理、商品管理、库存预测、采购建议、报表与多平台订单同步（Amazon/Shopee 已接，eBay/Lazada/TikTok Shop 未实现会抛错）。AI 功能包括竞品价格驱动的智能定价、RAG+LLM 多语言客服、产品描述生成、订单异常检测与选品推荐，AI 需配置 DeepSeek/OpenAI API Key。库存预测为启发式（移动平均+趋势+季节性因子），无 ML 依赖；RAG embedding 为 SHA-256 伪向量。README 自述多数收益数据为未经验证的目标值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Amazon/Shopee 订单同步与 4 家平台竞品价格抓取
- RAG 知识库 + LLM（DeepSeek/OpenAI）多语言客服，意图识别+路由+流式输出
- 智能定价：竞品价抓取 + 成本加成/利润率/季节因子动态调价
- AI 订单异常检测（8 规则 + 10 维评分，4 级风险处置）

## 适用场景

- 集中管理 Amazon/Shopee 多店铺订单与商品
- 自动抓取竞品价格并计算建议售价
- 用 RAG 知识库客服自动回复多语言买家咨询
- 预测库存趋势并生成补货建议

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: # 🌍 OmniTrade ERP - 跨境电商智能ERP系统
> L54: |💬 **外语客服头痛**|🌍 AI客服支持多语言，RAG知识库+LLM，7×24小时自动回复|
> L222: > 📌 **为什么明说「未实现」**：未实现的平台**调用时会明确抛 `PlatformApiException`**，

## 星数曲线

```mermaid
xychart-beta
    title "nplszfl/OmniTradeERP 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 137 --> 158
    line [138, 140, 141, 140, 141, 143, 144, 148, 149, 150, 152, 153, 155, 156, 157, 157]
```

2026-11-27 138 → 2026-12-26 157（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `16966c3ae925` · [字段定义](../../DATASET.md)*
