# qianhaoq/dota2.ai

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**Dota 2 玩家的赛后复盘教练：解析 .dem 录像出证据**

dota2.ai 是一个面向 Dota 2 玩家的赛后复盘工具（Web、JSON API、CLI 与 MCP 四种使用方式）。它下载并解析玩家的 .dem 录像，调用 23 个查询工具配合版本对应的技能/物品机制数据，在展示结论前对每个时间戳、数字与引用做代码级事实核验，输出本局失误点与改进建议，界面支持英文、简体中文、俄语、西班牙语。仓库内置一场真实比赛的解析结果，可离线演示；同时提供 PvE（Midway of Madness）模式的攻略页与 31 英雄 N5 出装/技能蓝图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 .dem 录像并事实核验每条结论（Trace v5/v6 证据链）
- Web / JSON API / CLI / MCP 四种接入方式
- 31 英雄 N5 视觉化出装与技能蓝图（25,790+ 场遥测）
- 界面支持英/简中/俄/西四种语言

## 适用场景

- 复盘自己的对局，查看团战、死亡与装备时间线的证据
- 输入 Steam 好友码查看各英雄胜率与教练建议
- 查询 PvE 模式各英雄的 N5 出装与攻略表
- 通过 MCP 或 CLI 在本地调用复盘分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v165`). Instead of guessing from end-of-game KDA, it downloads a
> L30: - **Focused Homepage, Community Discussions & Live Usage Monitor**: Lightweight landing page (`/`) with an interact

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 11 --> 43
    line [13, 27, 30, 31, 32, 33, 34, 35, 37, 38, 39, 41, 41]
```

2026-12-02 13 → 2026-12-24 41（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `842c4ac7a53d` · [字段定义](../../DATASET.md)*
