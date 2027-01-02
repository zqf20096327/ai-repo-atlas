# qianhaoq/dota2.ai

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**Dota 2 玩家的赛后复盘 AI 教练：基于比赛证据解释胜负**

面向 Dota 2 玩家的赛后复盘服务：粘贴比赛 ID 或 OpenDota/Dotabuff/STRATZ 链接，生成带引用的复盘报告，配合战术地图、3D 重建、回放日志逐秒核对技能释放、距离与经济数据。提供 Web、MCP 端点、HTTP/JSON API 与 CLI 多种入口，支持免费额度、自带 API Key（BYOK）与桌面端插件。复盘过程缓存于浏览器，服务器不持久化 Steam 历史与 API key。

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

- 带引用的复盘章节，可回放至对应决策时刻
- 23 个查找工具覆盖经济、团战、技能、视野等维度
- Web / MCP / HTTP API / CLI / 桌面端五种使用方式
- 支持四语言界面与免费额度、BYOK 两种接入

## 适用场景

- 输入比赛 ID 让教练解释这局为什么输
- 复盘关键团战时核对技能冷却与距离数据
- 通过 MCP 把赛后分析接入自己的助手
- 为战队或产品搭建战绩页面与团队机器人

## 场景标签

`数据分析` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L11: Paste a match ID to see why the game went your way or slipped away. Revisit a turning point, check lanes, teammates
> L112: Start in the browser or connect your model. You can share the exact play or export a PNG poster from the full repo
> L114: ### 2. DeepSeek Harness Desktop (`@qianhaoq/dsh-dota2ai`)

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 29 --> 44
    line [30, 31, 32, 33, 34, 35, 37, 38, 39, 41, 42, 43, 43]
```

2026-12-04 30 → 2027-01-02 43（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4ee106f6e92c` · [字段定义](../../DATASET.md)*
