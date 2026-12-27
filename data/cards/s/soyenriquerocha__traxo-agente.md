# soyenriquerocha/traxo-agente

⭐ 12 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/soyenriquerocha/traxo-agente) · 个人维护

**在 Claude 内运营电商的 agent：物流、追踪、营销与开店**

以 Claude Code 插件形式安装的开源 agent，覆盖订单到发货全流程：询价比选承运商、货到付款风险确认、生成面单并回写店铺、包裹追踪与派送异常处理；同时提供店铺审计、基于自有 UGC 素材的广告生成、WhatsApp/Instagram/Messenger 统一收件箱、带 ROAS 的营销活动，以及从商品目录生成 Shopify 主题的建店器。带 Web 面板与活动记录，写/花/删操作需 confirm 确认；首个完整支持市场为哥伦比亚。部署支持本机或 Railway（需 Node 24 与 Postgres）。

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

- 12 个 Claude 技能、4 个 agent 与含 41 个工具的 MCP 服务器
- 承运商自动比选并解释依据，货到付款先经 WhatsApp 确认再出面单
- 写/花费/删除类工具需 confirm:true，活动与花费全程记录
- AI 为可选配置（自带 Claude key），额度用尽时回退为规则回答

## 适用场景

- 从 Claude 对话查询销量、订单位置与广告效果
- 自动比选哥伦比亚承运商并处理货到付款确认
- 统一收件箱管理 WhatsApp/Instagram/Messenger 客服消息
- 用自有 UGC 视频与商品图生成广告素材

## 场景标签

 · 领域:电商/物流自动化

## 证据(README 行号)

> L20: Traxo is an **open-source agent that runs your e-commerce from inside Claude**. When an order comes in it quotes ca
> L63: 2. Asks **where to run it** (your computer or a cloud like Railway), **which platform your store uses** (Shopify, T
> L129: With the plugin installed you get **12 skills** (`instalar`, `constructor`, `start`, `conectar`, `pedidos`, `envio

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/traxo-agente 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-12 11 → 2026-12-27 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `f8cd61968174` · [字段定义](../../DATASET.md)*
