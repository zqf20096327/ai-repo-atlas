# RicterZ/AL1S-WMS

⭐ 39 · TypeScript · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/RicterZ/AL1S-WMS) · 个人维护 · 中文 README

**给家庭管理库存/采购/开支的自托管系统，支持 AI agent 经 MCP 协助**

面向家庭场景的自托管仓库管理器：库存按批次与流水记录、支持 FEFO 出库与临期提醒，采购与财务共用一条数据链路（收货生成批次与交易，成本回写预算与价格历史）。系统暴露 Streamable HTTP MCP 接口，配合家庭级/账户级令牌让 AI agent 在授权范围内查询与操作，敏感写入需确认并使用幂等键。部署依赖 Docker Compose，数据存 SQLite，可经 HACS 作为 Home Assistant 自定义集成接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批次级库存模型：FEFO 出库、临期高亮、盘点差异入账
- MCP 端点覆盖库存/采购/财务分析，家庭级令牌隔离
- 月度总预算与父子类别预算，实际/计划/预测支出联动
- HACS 自定义集成，提供 Home Assistant 看板卡片与自动化状态

## 适用场景

- 记录家里的食品、药品、耗材在哪、还剩多少、何时过期
- 把购物计划、收货成本和月度预算连在一张流水上
- 让 AI agent 代查库存与补货建议，同时保留关键操作的审批

## 场景标签

 · 领域:家庭管理/个人 ERP

## 证据(README 行号)

> L17: Stocktaking, purchasing, and finance share one data trail. Receiving a purchase creates a stock batch and transacti
> L89: - MCP covers home status, items, locations, categories, batches, receipts, issues, transfers, stocktakes, purchasin

## 星数曲线

```mermaid
xychart-beta
    title "RicterZ/AL1S-WMS 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-25", "2026-12-06"]
    y-axis "stars" 32 --> 40
    line [33, 36, 37, 39, 39]
```

2026-11-06 33 → 2026-12-06 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8074107e0c1f` · [字段定义](../../DATASET.md)*
