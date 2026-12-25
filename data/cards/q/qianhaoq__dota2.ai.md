# qianhaoq/dota2.ai

⭐ 41 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**面向 Dota 2 玩家的赛后复盘教练，基于 .dem 录像给出证据化分析**

AI 驱动的 Dota 2 赛后复盘服务：下载并解析 Valve/完美世界的 .dem 录像，调用 23 个查询工具配合版本精确的英雄/物品机制数据，对输出中的每个时间戳、数字与引用在代码层做事实核查，再给出本场问题定位与出装/打法建议，支持英语、简体中文、俄语、西班牙语。交付形态包括 Web 界面、JSON API、CLI 与 MCP；另含针对 PvE 模式的攻略 Agent、N5 战斗速查表、社区论坛与零 PII 使用统计面板。仓库内置一场真实对局（#9100904020）作为示例。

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

- 解析 .dem 录像并调用 23 个查询工具生成复盘结论
- 对每条结论的时间戳、数字、引用做代码级事实核查
- Web / JSON API / CLI / MCP 四种使用方式，四语言输出
- PvE 攻略 Agent 基于约 25,790 条 N5 遥测生成战斗速查表

## 适用场景

- 复盘一场输掉或险胜的对局，定位关键转折点
- 分析某个英雄反复失败的原因并决定下一把选谁
- 查看 31 个英雄的 N5 胜率与开局推荐

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v166`). Instead of guessing from end-of-game KDA, it downloads a
> L20: - **AI-Native PvE Co-Pilot & Live `.dem` Replay Audit.** A sticky right-hand **AI PvE Co-Pilot** (or full-screen ta
> L30: - **Focused Homepage, Community Discussions & Live Usage Monitor**: Lightweight landing page (`/`) with an interact

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 11 --> 43
    line [13, 27, 30, 31, 32, 33, 34, 35, 37, 38, 39, 41, 41]
```

2026-12-02 13 → 2026-12-25 41（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `04637e9b6f05` · [字段定义](../../DATASET.md)*
