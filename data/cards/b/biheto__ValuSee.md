# biheto/ValuSee

⭐ 42 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/biheto/ValuSee) · [官网](https://valusee.com) · 个人维护 · 中文 README

**给消费者的 AI 购物决策与省钱助手：同款识别+到手价核算**

面向消费者 Web/PWA 的购物决策平台，配合 Manifest V3 浏览器扩展采集淘宝/天猫/京东/拼多多商品页信息。核心机制：多 Agent 工作流（Intent/Product/SKU Matching/Price/Review/Risk/Recommendation/Supervisor/Reporter）拆解购物决策，价格计算与关键风险规则由确定性事实层复核；SKU 匹配核对品牌、代次、容量、地区版本等字段。限制：智能对比必须使用用户自配的 OpenAI 兼容服务，不回退平台 Key；无平台授权时部分数据源保持空结果，不自动下单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKU 匹配区分不同配置、代次、套装、地区版本与新旧状态
- 保留每项优惠条件的到手价完整算式与来源记录
- 9 类角色的多 Agent 购物工作流 + 确定性价格复核层
- 目标价监控、保价/退货/保修期限等买后管理

## 适用场景

- 买前核对多个候选商品是否真正同款并比较到手价
- 从模糊需求出发让 AI 导购给出可溯源的推荐报告
- 设置目标价监控并在降价或售后期限临近时收到提醒
- 管理订单、发票、保价与保修等买后记录

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  把商品链接、截图或购买需求交给 AI，分清是不是同款，算清真实到手价，判断适不适合你，并持续跟进降价、保价和售后期限。
> L90: 购物工作流由 Intent、Product、SKU Matching、Price、Review、Risk、Recommendation、Supervisor 和 Reporter 等角色协作完成。价格计算和关键风险规则由确定性事实
> L122: |用户 LLM|智能对比必须使用用户自己的 OpenAI 兼容文本/视觉服务；密钥加密保存，不回退到平台 Key|

## 星数曲线

```mermaid
xychart-beta
    title "biheto/ValuSee 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-19", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-11"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 40, 41, 42, 42]
```

2026-11-12 37 → 2026-12-11 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `bf3c790d8566` · [字段定义](../../DATASET.md)*
