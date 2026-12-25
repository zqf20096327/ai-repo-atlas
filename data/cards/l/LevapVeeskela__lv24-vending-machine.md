# LevapVeeskela/lv24-vending-machine

⭐ 3 · Go · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/LevapVeeskela/lv24-vending-machine) · 个人维护

**为交易机器人提供本地影子信号门：AI 二次意见过滤入场信号**

本地运行的交易信号审查网关：机器人向回环 HTTP API 发送入场信号，网关调用用户自配密钥的决策模型给出第二意见，判定与结果写入 SHA-256 哈希链的 append-only SQLite 日志；随后用已收盘 K 线对入场打标签，报告过滤该信号本会有利还是有害。仅影子模式，不下单，live 配置被校验拒绝。Go 实现，提供 vend CLI、合成 demo、离线回放与 G1 报告（≥100 标注、≥7 天）。预发布 0.1.0-m1，二进制未发布，仅 Windows 与 WSL Ubuntu 部分验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地影子网关：只评估并记录信号，永不下单
- 决策模型 BYOK 二次意见 + 哈希链 append-only 日志
- 用收盘 K 线回溯标注，输出 ALLOW/REJECT 收益对比与 95% 区间
- G1 准入机制：≥100 标注决策、≥7 UTC 天、最大间隔 ≤36h，demo 数据不计入

## 适用场景

- 给 Freqtrade 等现有机器人的入场信号加一道独立审查
- 用内置 EMA 趋势信号源评估过滤策略的历史效果
- 以脱敏 Markdown 报告分享过滤器的表现统计

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: LV24 Vending is a local shadow gate for trading signals. Your bot sends an
> L17: |What|Local shadow gate: advisory decision model, hash-chained journal, outcome labeler, G1 report|
> L19: |Mode|Shadow only: no orders, no OMS, no live execution; `live` is rejected by config validation|

## 星数曲线

```mermaid
xychart-beta
    title "LevapVeeskela/lv24-vending-machine 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a5423e7e8d70` · [字段定义](../../DATASET.md)*
