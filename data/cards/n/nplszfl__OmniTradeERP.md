# nplszfl/OmniTradeERP

⭐ 165 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nplszfl/OmniTradeERP) · [官网](https://github.com/nplszfl/OmniTradeERP/blob/master/docs/Home.md) · 个人维护 · 中文 README

**面向跨境电商卖家的开源智能ERP系统**

以 Java 21 + Spring Cloud + Vue 3 构建的微服务跨境电商 ERP，覆盖订单管理、商品管理、采购、库存预警、物流渠道与报表等模块；订单同步已实现 Amazon（SP-API）与 Shopee（Open API），eBay/Lazada/TikTok Shop 订单同步未实现、仅支持竞品价格抓取。AI 部分包括基于 RAG 知识库 + LLM（DeepSeek/OpenAI）的多语言客服助手、竞品价格监控定价、SEO 产品描述生成；库存预测为移动平均等启发式方法，非机器学习模型。提供 Docker Compose 与 Kubernetes 部署，README 声明多项收益指标为目标值、尚未在生产环境验证。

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

- Amazon/Shopee 订单同步已实现，另有 4 个平台支持竞品价格抓取
- RAG 知识库 + LLM 的多语言 AI 客服（中/英/日/韩/泰）
- 库存预测采用移动平均+趋势+季节性因子启发式，模块内无 ML 依赖
- 23 个可启动微服务模块，Docker Compose 与 K8s 部署脚本

## 适用场景

- 统一管理 Amazon/Shopee 店铺订单与商品
- 用 AI 客服自动回复多语言买家咨询
- 抓取竞品价格辅助定价决策

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L53: |📦 **库存预测靠猜**|📈 库存趋势预测（启发式：移动平均+趋势+季节性因子）+ 智能补货建议，不再缺货不积压|
> L105: - ✅ RAG知识库 + LLM（DeepSeek/OpenAI）
> L247: |🛍️ Amazon|✅ 已完成（SP-API 签名）|✅ 已完成|

## 星数曲线

```mermaid
xychart-beta
    title "nplszfl/OmniTradeERP 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 139 --> 167
    line [141, 143, 144, 148, 149, 150, 152, 153, 155, 156, 157, 159, 161, 164, 165, 165]
```

2026-12-04 141 → 2027-01-02 165（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `9ca6eb0fb429` · [字段定义](../../DATASET.md)*
