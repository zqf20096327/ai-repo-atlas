# brillcp/PocketDex

⭐ 134 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/brillcp/PocketDex) · 个人维护

**SwiftUI 编写的 Pokedex 应用，含规则 AI 对战与本地多人**

基于 PokeAPI 的 SwiftUI 应用，提供全图鉴浏览、野生对战、捕捉与训练循环、商店系统和通过 MultipeerConnectivity 的本地多人对战。对战 AI 为规则型，经全图鉴模拟检验。采用 Swift 6 严格并发、MVVM 架构与协议导向设计，内置背景 @ModelActor 的 SwiftData 存储管线，README 详细记录并发模型、SOLID 审计与依赖注入结构。面向学习现代 SwiftUI 模式的 iOS 工程师及早期学习者，代码附有解释性注释。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于规则的对战 AI，由全图鉴模拟检验
- MultipeerConnectivity 本地多人对战，host 权威架构
- Swift 6 语言模式编译期数据竞争检查
- 捕捉概率遵循原作公式，支持多种精灵球类型

## 适用场景

- 浏览全图鉴并捕捉、训练宝可梦队伍
- 与附近朋友进行本地多人对战
- 学习 Swift 6 并发与 MVVM 架构的实际应用

## 场景标签

 · 领域:移动应用/游戏

## 证据(README 行号)

> L12: PocketDex+ is a SwiftUI app built on top of the PokeAPI, with a working turn-based Pokemon battle mode against a **
> L47: - ✅ **Battle AI**: rule-based AI from PokeBattleKit, with wild opponents met at their species' natural level.

## 星数曲线

```mermaid
xychart-beta
    title "brillcp/PocketDex 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 133 --> 139
    line [138, 137, 136, 135, 136, 134, 134]
```

2026-11-19 138 → 2026-12-18 134（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1d66992962c9` · [字段定义](../../DATASET.md)*
