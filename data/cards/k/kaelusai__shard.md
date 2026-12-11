# kaelusai/shard

⭐ 48 · Kotlin · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/kaelusai/shard) · [官网](https://shard.ac) · 组织维护

**Minecraft 服务器的开源 ML 反作弊插件，检测 killaura 与 aim assist**

以 Paper/Folia 插件形式运行的战斗反作弊：AI 模型在 Shard 云端分析玩家鼠标移动数据，检测 killaura 与 aim assist。插件通过官方 Shard API 接入，需在 app.shard.ac 注册账号并在面板中授权服务器；提供 Flash（免费档）与 Pro 两个模型，API 不可用时可将 AI 检查关闭。自带违规警报、实时监控、玩家档案与历史记录命令，支持按模型粒度的权限控制，数据默认存 SQLite，也可选 MySQL/MariaDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 模型分析鼠标移动，检测 killaura 与 aim assist
- 云端检测通过官方 Shard API 完成，面板选型 Flash/Pro 两个模型
- 内置 /shard monitor 实时监控、历史查询与数据采集标注命令
- 按模型粒度的权限节点（check/alerts/monitor 等 7 种 action）

## 适用场景

- 给 Paper/Folia 服务器增加基于机器学习的战斗作弊检测
- 管理员实时监控可疑玩家的 AI 检测数据
- 收集并标注对局数据用于改进检测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L30: Shard is an open-source combat anti-cheat for Minecraft servers. An AI model checks the player's mouse movement and
> L34: Shard's AI check uses the official Shard API. Create an account at app.shard.ac to get access.
> L43: If API access is not available yet, disable the AI check for now.

## 星数曲线

```mermaid
xychart-beta
    title "kaelusai/shard 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-12-11"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-11-12 47 → 2026-12-11 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fa7a1af98020` · [字段定义](../../DATASET.md)*
