# Bloodshed-Rain/TheMAGI

⭐ 16 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Bloodshed-Rain/TheMAGI) · [官网](https://themagi.gg) · 个人维护

**Smash Bros. Melee 玩家的本地回放统计与 AI 教练工具**

面向 Slippi 回放数据的 Electron 桌面应用，将 Slippi 游戏、回放复盘、统计数据与教练建议整合在一起。核心功能包括内嵌游玩（Windows）、Cornerman 实时统计与局间建议、Game Theater 回放跳转与片段播放、角色/趋势/对局分析，以及 Practice 计划和 Oracle 问答。统计基于回放自身帧数据计算。本地优先：回放与统计数据留在本机，AI 教练为可选功能，需在设置中自行接入 AI 服务；Play Mode 需自备 Slippi Dolphin 与 Melee 游戏文件。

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

- 读取 .slp 回放帧数据计算统计，全部功能共享同一套统计定义
- Cornerman 实时统计与局间建议，支持语音播报
- Oracle 问答与 Practice 训练计划基于用户选择接入的 AI 服务生成
- 支持 OBS 浏览器源集成与高光片段自动回放

## 适用场景

- 赛后复盘自己的对局，查看角色 matchup 与技术统计
- 对局间隙获得局间建议和训练计划
- 为下一场对手准备 scouting report
- 配合 OBS 直播展示实时统计与高光提示

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: MAGI brings Slippi, replay review, stats, and coaching together so you can spend more time playing and working on y
> L43: Live stats work without AI. Connect an AI service if you want the between-game advice.
> L105: MAGI itself is free. Your replay library, stats, trends, notes, and Play Mode work without an AI account.

## 星数曲线

```mermaid
xychart-beta
    title "Bloodshed-Rain/TheMAGI 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 17
    line [12, 13, 14, 15, 16, 16]
```

2026-12-04 12 → 2027-01-02 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8aba5a94f51c` · [字段定义](../../DATASET.md)*
