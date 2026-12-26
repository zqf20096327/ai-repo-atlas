# DaizeDong/shopping-aggregator

⭐ 12 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/DaizeDong/shopping-aggregator) · [官网](https://daizedong.github.io/projects/) · 个人维护 · 中文 README

**面向购物者的 Claude Code 比价技能：跨店比出含税费折后到手价**

以 Claude Code Skill 形式分发的购物比价技能：用户询问某型号在哪买或是否等促销时，它逐店核对同一 SKU，叠加运费、税费与关税，计入购物车可用折扣，输出带日期的排名及库存与卖家信息，并以独立条目展示延迟返现、标注未知成本与无法核查的店铺。买或不买的决策会查找价格历史。每个买家的偏好与会员资料存于私有配套仓库以隔离档案；结果覆盖度依赖宿主接入的数据源，登录渠道需运行时人工登录，且不代替用户下单或自动认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨店核对同一 SKU 并计算含运费、税、关税与购物车折扣的到手总价
- 输出带日期的排名，含库存、卖家、延迟返现与覆盖缺口说明
- 买家档案存放于私有配套仓库，支持多人使用且互不混淆
- 买/等决策场景下查找价格历史

## 适用场景

- 比较同一商品在各店铺的到手总价后再下单
- 比较酒店房价与机票价格
- 判断某商品该现在买还是等促销

## 场景标签

 · 领域:电商/购物辅助工具

## 证据(README 行号)

> L5: A price comparison skill for Claude Code that helps shoppers find the lowest verified checkout total across stores.
> L13: Ask where to buy a particular model or whether to wait for a sale. The skill checks the same variant at each store,
> L25: - A shopping engine, an MCP server or a price-alert service. It orchestrates existing

## 星数曲线

```mermaid
xychart-beta
    title "DaizeDong/shopping-aggregator 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-22", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-10 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `695510652104` · [字段定义](../../DATASET.md)*
