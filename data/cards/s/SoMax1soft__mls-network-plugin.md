# SoMax1soft/mls-network-plugin

⭐ 19 · Java · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/SoMax1soft/mls-network-plugin) · [官网](https://mlsac.net) · 组织维护

**给 Minecraft 服务器提供基于神经网络的作弊行为检测插件**

MLSAC 是一个运行在 Paper/Spigot/Folia 服务端的机器学习反作弊插件：插件采集玩家战斗中的瞄准、点击、移动特征窗口并发送至 MLSAC 云端，由神经网络对 KillAura、TriggerBot、AimAssist、Reach 进行评分，处罚动作（警报、减伤、踢出、封禁）在 mlsac.net 的预设中配置。需从 mlsac.net 获取许可密钥（含免费计划）；多服务器网络可经 Redis 共享玩家缓冲数据。公开源码不含官方构建所用的 Ultra 受保护传输。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 采集特征窗口上传云端，神经网络评分 KillAura/TriggerBot/AimAssist/Reach
- 支持 BungeeCord/Velocity 网络下通过 Redis 共享玩家缓冲与违规记录
- 提供 FLARE 模型检测 Crystal PvP 作弊（付费计划）
- 模块化构建：core/pipeline/features/suppression/app

## 适用场景

- 给 Paper/Spigot/Folia 服务器加装机器学习反作弊检测
- 跨多个子服务器保持玩家的违规等级与检测历史
- 按预设自动执行警报、减伤、踢出或封禁处罚

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **MLSAC** is a machine-learning anticheat. The plugin watches how players fight — aim, clicks, movement
> L4: around the target — and sends compact feature windows to the MLSAC cloud, where neural networks score
> L5: them for KillAura, TriggerBot, AimAssist and Reach. What happens to a cheater (alerts, damage

## 星数曲线

```mermaid
xychart-beta
    title "SoMax1soft/mls-network-plugin 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-09", "2026-12-20", "2026-12-22"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 17, 18, 19, 19]
```

2026-11-23 13 → 2026-12-22 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c37caf36efa5` · [字段定义](../../DATASET.md)*
