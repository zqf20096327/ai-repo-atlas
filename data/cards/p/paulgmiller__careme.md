# paulgmiller/careme

⭐ 13 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/paulgmiller/careme) · [官网](https://careme.cooking) · 个人维护

**根据本地超市库存用 LLM 生成每周食谱与购物清单的应用**

Careme 以位置为入口选择用户偏好的杂货店，读取门店生鲜肉类与当季农产品库存，据此生成覆盖多种菜系与烹饪风格的每周膳食计划，并提供食谱聊天与邮件发送。商店接入按 locations→staples→ordering 三层接口扩展（Kroger、Albertsons、Instacart 等），配方生成依赖 OpenAI API key，支持 mock 模式在无外部凭证下本地测试。源码以 Go 实现，许可为 BUSL-1.1，README 面向开发者给出开发、测试与部署配置说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取门店库存后由 LLM 生成每周膳食计划与食谱
- Kroger/Instacart 等购物清单转移与购物车对接
- 三层 provider 接口（locations/staples/ordering）支持扩展新商店
- mock 模式与 Playwright 浏览器测试支持本地开发

## 适用场景

- 根据附近超市的现有食材生成一周菜谱
- 把生成的食谱清单转移到 Instacart/Kroger 购物车
- 接入新的本地商店或配送服务作为数据源

## 场景标签

 · 领域:生活服务/烹饪

## 证据(README 行号)

> L1: Careme is your personal chef and sommilier. It will
> L3: 1. Take your favorite grocery store based on location
> L5: 3. Generate a weekly meal plan from a variety of cuisines and cooking styles.

## 星数曲线

```mermaid
xychart-beta
    title "paulgmiller/careme 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-22", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d2177fdf678d` · [字段定义](../../DATASET.md)*
