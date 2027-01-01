# qianhaoq/dota2.ai

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**解析 Dota 2 录像的赛后 AI 教练，提供证据化复盘**

dota2.ai 是面向 Dota 2 玩家的赛后复盘工具，以 v166 版本提供 Web、JSON API、CLI 与 MCP 四种使用方式。它下载并解析 Valve / Perfect World 的 .dem 录像，调用 23 个检索工具并结合补丁版本的能力与物品机制数据，在代码层核对时间戳与数值后生成本场比赛的问题诊断与出装、打法建议，支持英语、简体中文、俄语、西班牙语输出。此外包含 PvE 攻略生成、多人赛后回顾、社区论坛与零 PII 使用统计面板。许可证为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 解析 .dem 录像并用 23 个工具对每条结论做代码级事实核查
- Web / JSON API / CLI / MCP 四种接入方式
- 支持最近 30 场 PvP 比赛的角色分工诊断与 How to Win Playbook
- 3D 英雄数字人教练与 3-5 幕赛前简报剧场

## 适用场景

- 复盘一场输掉的比赛，查看分阶段的失误与改进建议
- 输入 Steam 好友码查看自己各英雄的对局记录并询问败因
- 为 N5（Midway of Madness）挑战获取英雄开局与出装蓝图
- 五人车队生成赛后集体回顾海报

## 场景标签

 · 领域:游戏/电竞分析

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v166`). Instead of guessing from end-of-game KDA, it downloads a
> L20: - **AI-Native PvE Co-Pilot & Live `.dem` Replay Audit.** A sticky right-hand **AI PvE Co-Pilot** (or full-screen ta

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 26 --> 44
    line [27, 30, 31, 32, 33, 34, 35, 37, 38, 39, 41, 42, 43, 43]
```

2026-12-03 27 → 2027-01-01 43（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7c96d909a304` · [字段定义](../../DATASET.md)*
