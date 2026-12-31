# nplszfl/OmniTradeERP

⭐ 164 · Java · MIT · 推送 2026-12-29 · [GitHub](https://github.com/nplszfl/OmniTradeERP) · [官网](https://github.com/nplszfl/OmniTradeERP/blob/master/docs/Home.md) · 个人维护 · 中文 README

**跨境电商多平台ERP：订单同步与AI定价/客服/库存预测**

基于 Java 21 + Spring Cloud 微服务（含 Nacos/Sentinel/Gateway）与 Vue 3 前端的跨境电商 ERP，含 23 个可启动模块。功能覆盖订单管理、商品管理、采购、报表与平台对接；Amazon/Shopee 订单同步已完成，eBay/Lazada 等仅支持竞品价格抓取且调用会抛错。AI 部分包括竞品比价定价、库存趋势预测（README 明确说明为移动平均+趋势+季节因子的启发式，非机器学习模型）、基于 RAG+LLM 的多语言客服与商品描述生成。部署提供 Docker Compose 与 Kubernetes 两种方式，演示账号 admin/admin123。README 中多个效率提升数字标注为「目标值，尚未在生产环境验证」。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Amazon（SP-API）与 Shopee（Open API）订单同步已完成
- AI 客服：RAG 知识库 + LLM（DeepSeek/OpenAI），多语言，流式输出
- 库存预测为启发式算法（移动平均+趋势+季节因子），模块内无 ML 依赖
- 未实现的平台调用时明确抛 PlatformApiException 并有测试锁定

## 适用场景

- 集中管理 Amazon/Shopee 多店铺订单
- 抓取 Amazon/eBay/Shopee/Lazada 竞品价格辅助定价
- 用 RAG 知识库客服自动回复多语言买家咨询
- Docker/K8s 部署企业级电商后台

## 场景标签

`RAG` `聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L51: |🏪 **多平台切换太麻烦**|Amazon、Shopee 已真实对接；竞品价格覆盖 Amazon/eBay/Shopee/Lazada|
> L54: |💬 **外语客服头痛**|🌍 AI客服支持多语言，RAG知识库+LLM，7×24小时自动回复|
> L98: - ✅ 库存趋势预测（移动平均 + 趋势 + 季节性因子；**非机器学习模型**，模块内无 ML 依赖）

## 星数曲线

```mermaid
xychart-beta
    title "nplszfl/OmniTradeERP 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 138 --> 166
    line [141, 140, 141, 143, 144, 148, 149, 150, 152, 153, 155, 156, 157, 159, 161, 164]
```

2026-12-02 141 → 2026-12-31 164（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c99ad38b7e76` · [字段定义](../../DATASET.md)*
